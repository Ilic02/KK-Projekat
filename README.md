# Projekat iz predmeta **Konstrukcija kompilatora** — LLVM optimizacioni prolazi

Projekat iz predmeta **Konstrukcija kompilatora**. Sadrži dva samostalna LLVM
optimizaciona prolaza (pass-a), svaki u svom direktorijumu, sa test primerima
i pratećom prezentacijom koja objašnjava algoritam korak po korak.

| Prolaz | Direktorijum | LLVM Pass Manager | Šta radi |
|---|---|---|---|
| **Dead Argument Elimination (DAE)** | [`DeadArgumentElimination/`](./DeadArgumentElimination) | New PM (`ModulePass`) | Uklanja neiskorišćene argumente iz potpisa funkcija i prepravlja sva mesta poziva u skladu s tim. |
| **Dead Store Elimination (DSE)** | [`DeadStoreElimination/`](./DeadStoreElimination) | Legacy PM (`FunctionPass`) | Uklanja `store` instrukcije čija upisana vrednost se nikad ne pročita, koristeći backward data-flow liveness analizu preko CFG-a. |

---

## Sadržaj

- [Dead Argument Elimination](#dead-argument-elimination)
- [Dead Store Elimination](#dead-store-elimination)
- [Zahtevi](#zahtevi)
- [Autori](#autori)

---


## Dead Argument Elimination

**Fajlovi:** [`DeadArgumentEliminationPass.cpp`](./DeadArgumentElimination/DeadArgumentEliminationPass.cpp) ·
[`test.c`](./DeadArgumentElimination/test.c) ·
[`presentation.md`](./DeadArgumentElimination/presentation.md)

Prolaz pronalazi funkcije koje imaju argumente bez ijedne upotrebe u telu
(`Arg.use_empty()`) i prepravlja i potpis funkcije i svako mesto poziva tako
da se ti argumenti više ne prosleđuju. Tipičan slučaj gde je ovo korisno:
čišćenje posle interproceduralne propagacije konstanti, kada neki parametar
postane nekorišćen jer je zamenjen konstantom u telu funkcije.

Tok jedne iteracije (`runOneIteration`):

1. **Označi** funkcije koje imaju bar jedan neiskorišćen argument.
2. **Pronađi indekse** mrtvih argumenata za svaku takvu funkciju.
3. **Izračunaj preživele** parametre (`originalni − mrtvi`), čuvajući mapu
   `originalni indeks → tip`.
4. **Napravi novi `FunctionType`** samo sa preživelim parametrima
   (povratni tip i `vararg` flag ostaju isti).
5. **Napravi novu funkciju** i `splice`-uj (premesti, bez kopiranja) staro
   telo u nju.
6. **RAUW** (`replaceAllUsesWith`) — telo posle `splice`-a i dalje referencira
   stare `Argument` objekte, pa se svaki od njih zamenjuje odgovarajućim
   novim argumentom.
7. **Prepravi sva mesta poziva** — za svaki `CallBase` koji poziva staru
   funkciju, napravi novi poziv koji prosleđuje samo preživele operande.
8. **Odloženo obriši** stare pozive i staru funkciju (brisanje tokom
   iteracije kroz `users()` bi pokvarilo iteraciju).

`run()` ponavlja `runOneIteration` dok god ima izmena — jedan prolaz može
osloboditi novi mrtav argument (npr. `helper(x)` postane `helper()`, pa
pozivalac koji je prosleđivao `x` sad ima svoj mrtav argument), pa je
potrebna fiksna tačka.

Korak-po-korak objašnjenje sa primerima nalazi se u
[prezentaciji](./DeadArgumentElimination/presentation.md).

### Build

Prolaz koristi New Pass Manager i gradi se preko CMake-a:

```bash
cd DeadArgumentElimination
mkdir build && cd build
cmake -DLLVM_DIR=<putanja-do-LLVMConfig.cmake> ..
cmake --build .
```

### Pokretanje

```bash
clang -S -emit-llvm -Xclang -disable-O0-optnone test.c -o test.ll

opt -load-pass-plugin ./build/libDeadArgumentEliminationPass.so \
    -passes=dae -S test.ll -o test.opt.ll
```

---

## Dead Store Elimination

**Fajlovi:** [`DeadStoreEliminationPass.cpp`](./DeadStoreElimination/DeadStoreEliminationPass.cpp) ·
[`test.c`](./DeadStoreElimination/test.c) ·
[`DeadStoreEliminationPassPresentation.md`](./DeadStoreElimination/DeadStoreEliminationPassPresentation.md)

Ideja: pointer je **live** (živ) u nekoj tački programa ako postoji bar jedna
putanja izvršavanja na kojoj će se vrednost s te adrese pročitati pre nego što
se ponovo upiše. `store` u adresu koja u tom trenutku nije live je **mrtav
store** i može se bezbedno obrisati.

Pošto liveness zavisi od onoga što dolazi *posle* trenutne instrukcije, ceo
prolaz radi **unazad**:

- `load %p` → `%p` postaje live (`insert`)
- `store %p, v` → `%p` postaje dead (`erase`) — store "gasi" potrebu za tim
  što je bilo pre njega

Kako CFG može imati petlje (ciklične zavisnosti između blokova), `LiveIn`/`LiveOut`
skupovi za sve blokove se računaju **fixpoint iteracijom** dok se više ništa
ne menja. Kada su liveness skupovi tačni, prolaz ponovo ide unazad kroz svaki
blok i briše store-ove čiji pointer u tom trenutku nije živ. Pošto brisanje
može otkriti nove mrtve store-ove, ceo proces (liveness + brisanje) se
ponavlja dok jedna runda ništa ne promeni.

> Napomena: analiza upoređuje pointere po sintaksičkom identitetu
> (`Value*`), bez alias analize — ispravnost zavisi od toga da se adrese
> ne aliasuju.

Detaljno objašnjenje algoritma, uključujući primere kroz grananje i
multi-basic-block funkcije, nalazi se u
[prezentaciji](./DeadStoreElimination/DeadStoreEliminationPassPresentation.md).

### Build

Prolaz je napisan kao klasičan (legacy) `FunctionPass`, pa se gradi direktno
preko `clang++`, bez CMake-a:

```bash
cd DeadStoreElimination
clang++ -fPIC -shared DeadStoreEliminationPass.cpp \
    $(llvm-config --cxxflags) -o libDSE.so
```

### Pokretanje

```bash
# LLVM IR bez optnone/O0 markera, da bi opt mogao da menja IR
clang -S -emit-llvm -Xclang -disable-O0-optnone test.c -o test.ll

opt -load libDSE.so -my-dse -S test.ll -o test.opt.ll
```

Pass ispisuje na `stderr` svaki store koji eliminiše (`Dead store eliminated: ...`).

---

## Zahtevi

- LLVM / Clang (uključujući `opt`, `llvm-config` i razvojne headere) — pass-evi
  koriste LLVM IR API, pa je potrebna ista major verzija LLVM-a s kojom se
  gradi i s kojom se pokreće `opt`.
- CMake ≥ 3.20 (samo za DAE).
- Kompajler sa podrškom za C++17.

## Autori

- [Vasilije Paunović](https://github.com/vasapaun)
- [Nikola Ilić](https://github.com/Ilic02)
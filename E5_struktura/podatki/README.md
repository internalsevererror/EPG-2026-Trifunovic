# Podatki za vajo 5: struktura populacij orla belorepca

- `structure.exe`: program STRUCTURE 2.3.4 za Windows (Pritchard et al. 2000), <https://web.stanford.edu/group/pritchardlab/structure.html>.
- `admixture/cv_napake.tsv`: napaka navzkrižnega preverjanja (CV) in verjetje (loglik) vseh 40 zagonov ADMIXTURE (K 1–8 × 5 ponovitev).
- `admixture/orel_struktura.fam`: 80 orlov v istem vrstnem redu kot vrstice v datotekah `.Q`.
- `admixture/ponovitve/`: deleži prednikov (matrike Q) vseh 40 zagonov, `orel_struktura_ld.K<K>.rep<ponovitev>.Q`.

ADMIXTURE 1.3.0 (Alexander et al. 2009) je tekel na strežniku z Linuxom: `admixture --cv -s <seme> orel_struktura_ld.bed <K>`,
nabor 80 orlov in 30.874 SNP-jev (vaja 5, filtriranje sorodnikov in LD). Ponovitve poravnamo in povprečimo v R (navodila vaje 5).

Vir genotipov: Hansen et al. (2023), *Molecular Ecology*. Podatki: Dryad, <https://doi.org/10.5061/dryad.fqz612jt8> (CC0).

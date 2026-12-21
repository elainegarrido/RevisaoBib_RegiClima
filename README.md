# PARISA-BA — revisão bibliográfica

Repositório das buscas bibliográficas do projeto PARISA-BA (dengue × clima, Bahia).

O protocolo completo (perguntas, strings, critérios, registro de execuções e decisões) está no
documento **Protocolo e diário de busca — PARISA-BA**: https://claude.ai/artifact/2rqVeaWGkqNGseeJwQFwnK

## Estrutura

```
buscas/
  B1_regiao_climatica/        regionalização climática da Bahia e do Nordeste
  B2_qualidade_vigilancia/    qualidade dos dados de vigilância e alertas de dengue
  B3_referencias_pendentes/   referências [ref] dos artigos
    strings.md                strings exatas usadas em cada base
    exportacoes/              arquivos exportados das bases
triagem/                      planilhas de triagem (CSV), uma por busca
referencias/                  biblioteca final (BibTeX ou RIS)
```

## Regras de nomes

- Exportações: `AAAA-MM-DD_base_Bn.ext` (ex.: `2026-12-22_scopus_B1.ris`)
- Triagem: `triagem/Bn_triagem.csv`
- Toda execução de busca também é registrada no protocolo, na tabela "Registro de execuções".

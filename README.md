# cymh-site

Este repositório publica cymhseguros.com.br pelo GitHub Pages. O código do site fica no monorepo da AMDLEMOS, em [amdlemos/site](https://github.com/amdlemos/site), na pasta `sites/cymhseguros`.

A cada mudança do site na `main` de lá, o workflow do monorepo avisa este repositório por `repository_dispatch` com o commit, e `.github/workflows/deploy.yml` builda esse commit e o publica. Um push na `main` daqui ou um disparo manual do workflow publica a `main` de lá. Domínio, `CNAME` e configuração do Pages ficam aqui.

O histórico do código até a mudança para o monorepo continua neste repositório.

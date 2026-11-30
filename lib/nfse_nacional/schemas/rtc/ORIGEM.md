# XSD do leiaute `:rtc` (NT 009, versão 1.01)

Esquemas oficiais da **produção restrita** da NFS-e Nacional, sem alterações:

- Pacote: `esquemas-xsd-producao-restrita-20261124.zip`, publicado em 24/11/2026 em
  https://www.gov.br/nfse/pt-br/biblioteca/documentacao-tecnica/producao-restrita
- SHA-256 do pacote: `1ca83c1a7929f6d5684c9a17700fe3d3a375e4ea12b7ccb832bfc369768902c0`
- Arquivos usados: `DPS_v1.01.xsd`, `tiposComplexos_v1.01.xsd`, `tiposSimples_v1.01.xsd`, `xmldsig-core-schema.xsd`.

Em relação ao pacote de 20/10/2026 (`esquemas_prod_restrita_20261020.zip`, SHA-256
`25fdcecc651a67a216496ab10d7566631e6ed10f721e37d62c7845dadb0ea267`), o `DPS_v1.01.xsd` e o `xmldsig` não mudaram;
`indDest` e `dest` foram do `IBSCBS` para o `infDPS` (obrigatório), o `comExt` trocou `vServMoeda` por `nFatura`/`vFatura`
opcionais e `nDI`/`nRE` por `nDUIMP`/`nDUE`, e o `mdPrestacao` mudou os códigos 3 e 4 e ganhou o 5.

Eles substituem a cópia derivada do pacote de 09/02/2026 que esta gem usava (o antigo `PATCH.md`): o pacote oficial
já traz `finNFSe` em `infDPS`, o `cNBS` antes de `xDescServ`, `CST`/`cClassTrib` direto em `trib` e o padrão de série
que aceita até 89999 (`[0-9]{1,4}|[0-8][0-9]{4}`). O grupo `vDedRed` deu lugar a `vAjusteBC`.

Para atualizar: baixe o pacote novo, substitua os arquivos, atualize este arquivo e rode `bundle exec rake test`.

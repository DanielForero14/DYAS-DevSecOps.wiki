# Cadena de suministro (opcional)

## Verificación de la firma

Cada imagen la firma el job `publicar` con cosign (firma sin llaves de Sigstore), con la identidad OIDC de `cd.yml` de este repositorio. La verificación se hizo desde la máquina del integrante:

```text
$ export GITHUB_REPOSITORY=DanielForero14/DYAS-DevSecOps
$ scripts/verificar-firma.sh ghcr.io/danielforero14/dyas-devsecops:sha-566f9d1
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
==> Firma válida: ghcr.io/danielforero14/dyas-devsecops@sha256:712bbc05264c8de3e0150f322495a70024b5df917d6ba49dfeb11558a26825c2
```

Con la identidad de otro repositorio (el original del curso), la misma imagen se rechaza:

```text
$ GITHUB_REPOSITORY=CesarAVegaF312/DYAS-DevSecOps scripts/verificar-firma.sh ghcr.io/danielforero14/dyas-devsecops:sha-566f9d1
failed to verify certificate identity: no matching CertificateIdentity found ...
  expected SAN value to match regex "^https://github\.com/CesarAVegaF312/DYAS-DevSecOps/\.github/workflows/cd\.yml@refs/(heads/main|tags/v...)$",
  got "https://github.com/DanielForero14/DYAS-DevSecOps/.github/workflows/cd.yml@refs/heads/main"
FIRMA NO VÁLIDA: ... no fue firmada por el workflow cd.yml de CesarAVegaF312/DYAS-DevSecOps. No se despliega.
```

La firma no dice que la imagen sea "segura", sino **quién la construyó**: solo se despliega lo que construyó el workflow `cd.yml` de este repositorio, desde `main` o desde un tag.

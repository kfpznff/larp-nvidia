# kfpznff

Dois patches em Rust da revisão local FB2A do Larp para Windows/NVIDIA:

- [BC7](0001-bc7-dictionary.patch): corrige a leitura das 32 palavras do dicionário e inclui teste de regressão.
- [DirectStorage](0002-dstorage-cache-directory.patch): separa o cache por identidade do decoder e cria a pasta antes de abrir os arquivos.

Os patches não formam uma build independente. Foram extraídos da árvore local do Larp com SIMD. Confira a compatibilidade com `git apply --check` em uma cópia separada antes de aplicá-los. Não há ganho comparativo de FPS validado.

[GPL-3.0](LICENSE) · [Origem e créditos](THIRD_PARTY_NOTICES.md)

**English:** Reviewed Rust patches only. No complete port, game files, binaries or measured performance claims are distributed here.

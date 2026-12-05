# kfpznff

Estudo comunitário de compatibilidade gráfica e desempenho no Windows com NVIDIA. Projeto não oficial. **Este repositório contém apenas documentação. Não há build, código-fonte do port ou download do jogo disponível aqui.**

## Escopo

- Auditar decodificação BC7, cache DirectStorage, pipelines D3D12 e cadência de quadros.
- Documentar limitações e reproduzir resultados antes de publicar comparações.
- Dar crédito a Larp, VIctory e seus contribuidores. Os materiais de terceiros continuam sujeitos às respectivas licenças. Não serão republicados arquivos do jogo, binários, caches, saves, chaves ou material retirado por solicitação de terceiros.

## Protocolo de benchmark

1. Registrar a revisão e o SHA-256 de cada build, driver, versão do Windows, GPU e configuração de renderização.
2. Na mesma máquina, usar uma cópia do mesmo save, rota, câmera e perfil gráfico. Registrar cache frio/quente separadamente. A configuração de interesse é Series S, 1280×720 interno e 1920×1080 de saída, com o mesmo upscaler e preset nas duas builds.
3. Rodar três repetições intercaladas de 90–120 s por versão, excluindo a transição de carregamento. Primeiro comparar FG desligado; depois repetir para cada backend de FG validado.
4. Separar FPS renderizado, interpolado e exibido. Reportar P95/P99, 1%/0,1% low, VRAM, latência e perdas. Não tratar quadros aceitos pelo DXGI como quadros exibidos. Guardar a captura por quadro utilizada para os cálculos.

**Situação:** comparação pareada e revisão de proveniência pendentes. Nenhuma alegação de ganho ou certificação externa.

## English

kfpznff is an unofficial Windows/NVIDIA graphics compatibility and benchmarking effort. This repository currently publishes documentation only. No port source, builds, game files, caches, or performance claims are published here. Reports will use paired hardware runs and distinguish native, generated, and displayed frames. Credit to the original Larp and VIctory contributors.

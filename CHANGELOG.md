# Changelog

All notable changes to this modified version are documented here.

## [Unreleased] - 2026-12-20

This is the first documentation and distribution update prepared for the modified version maintained
by Luiz Fernandes, based on the repository state of `v2026.5.2`.

### Funcionalidades adicionadas ou alteradas em relação ao projeto original

- Corpos físicos de projetor: corpo padrão, sem corpo e duplicação de objeto ativo.
- Offset e rotação do emissor.
- Modelos salvos de projetor com persistência entre sessões.
- Biblioteca de modelos salvos: salvar, aplicar, atualizar, importar e exportar.
- Presets de projetor e duplicação com preservação do estado visual.
- Cones de projeção: visualização, comprimento configurável, escala física e cópia de cones.
- Contornos de borda exportados para cones de projeção.
- Informações de tela projetada, incluindo escala e unidades da cena.
- Arrays de projetores linear, em grade e radial.
- Controlador editável para arrays vinculados e sincronização de rotação local.
- Independência de projetores em arrays e preservação de cores em arrays radiais e cones copiados.
- Painel recolhido **About Projector** para informações da versão modificada.

- Added clear attribution for the original Projectors project, Jonas Schell, and contributors.
- Added Luiz Fernandes as maintainer of this modified version and credited the modifications.
- Added a collapsed **About Projector** section in the Blender Projector panel with maintainer,
  original project, license, and repository information.
- Added `CREDITS.md` and ensured the existing full `LICENSE` is preserved for distribution.
- Made the release builder fail if `LICENSE` or `CREDITS.md` would be omitted from the package.
- Corrected the modified repository URL in the installation instructions and aligned the documented
  latest release with the manifest and existing `v2026.5.2` tag.
- Documented that release publication is triggered by pushing a `v*` tag, not by pushing directly to
  `main`.

## v2026.5.2 - 2026-05-02

Existing release tag. See the Git history for the complete feature and bug-fix history.

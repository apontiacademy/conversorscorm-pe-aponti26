**Português (Brasil)** | [English](README.en.md) | [Español](README.es.md)

# Conversor HTML para SCORM 1.2 (Moodle) — APONTI Academy

Ferramenta institucional aberta, gratuita e sem dependências externas para converter arquivos `.html` avulsos, apresentações de aula, exercícios interativos ou pastas web inteiras (HTML, CSS, JS e imagens) em pacotes **ADL SCORM 1.2 (`.zip`)** prontos para publicação no **Moodle** (`moodle.aponti.org.br` e demais ambientes AVA).

* **Usar online agora (Português):** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=pt)
* **English version:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=en)
* **Versión en Español:** [https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es](https://apontiacademy.github.io/conversorscorm-pe-aponti26/?lang=es)

---

## Objetivo do Repositório

Ajudar instrutores, docentes, tutores e equipes educacionais da **APONTI Academy / FAP** (e da comunidade aberta) a transformar rapidamente qualquer conteúdo web HTML em um pacote **SCORM 1.2** funcional para o Moodle, sem precisar de softwares pagos de autoria ou infraestrutura de servidor.

---

## Principais Vantagens

1. **100% gratuito e privado no navegador:** nenhum arquivo sai da sua máquina. A compactação `.zip` (CRC-32 / Deflate) e o manifesto `imsmanifest.xml` são gerados localmente no navegador, sem login e sem envio para servidores externos.
2. **Função de Atividade Avaliativa (Quiz SCORM 1.2) integrada:** permite montar perguntas de múltipla escolha diretamente na interface, definir a nota mínima de aprovação (`0%` a `100%`), calcular a pontuação real do aluno e enviar `cmi.core.score.raw` + status `passed` ou `failed` diretamente para o livro de notas do Moodle.
3. **Suporte completo a arquivo único ou pasta inteira:** aceita desde um único `.html` (ex.: slides de aula) até projetos completos com subpastas `assets/`, CSS, JavaScript e imagens.
4. **Alcance internacional (3 idiomas):** interface completa em **Português (`PT-BR`)**, **Inglês (`EN`)** e **Espanhol (`ES`)**, ajustando inclusive os textos do botão/quiz injetados no pacote final.
5. **Visual alinhado à identidade APONTI Academy:** layout limpo em coluna única, acessível por teclado e sem dependências de CDN externas.
6. **Automação em terminal (Python CLI):** inclui o script `conversor_scorm12.py` usando apenas a biblioteca padrão do Python 3.

---

## Modos de Rastreamento no Moodle (`scorm_api.js`)

| Modo | O que faz no pacote | Status enviado ao Moodle |
|---|---|---|
| **Botão de conclusão** | Injeta botão discreto *"Registrar conclusao no Moodle"* | `completed` + nota `100` |
| **Atividade avaliativa (Quiz)** | Injeta questionário configurável com cálculo de acertos (`0-100`) e tentativa de revisão | `passed` ou `failed` + nota `0-100` |
| **Ao abrir a página** | Registra conclusão automaticamente na abertura | `completed` + nota `100` |
| **Não alterar HTML** | Gera somente o `imsmanifest.xml` e empacota os arquivos | Controlado pelo seu próprio HTML |

---

## Como subir o pacote gerado no Moodle

1. Acesse o curso no Moodle (ex.: `moodle.aponti.org.br`), ative o **Modo de edição** e clique em **Adicionar uma atividade ou recurso**.
2. Selecione **Pacote SCORM**.
3. Informe o nome da atividade e arraste o arquivo `.zip` gerado para a área de upload.
4. Em **Conclusão de atividade**, selecione **Exigir status: Concluída** (ou **Aprovado** ao usar o modo Quiz) e clique em **Salvar e mostrar**.

---

## Uso via Linha de Comando (Python 3 — Zero Dependências)

```bash
# Converter um único arquivo HTML com botão de conclusão
python conversor_scorm12.py apresentacao.html --titulo "Workshop IA para QA" --saida workshop-scorm12.zip

# Converter uma pasta em modo Atividade Avaliativa (Quiz) com nota mínima 80%
python conversor_scorm12.py ./minha_pasta --titulo "Avaliacao Modulo 1" --modo quiz --nota-minima 80 --saida quiz-scorm12.zip
```

### Opções do CLI
* `--titulo`: Título exibido no Moodle (padrão: tag `<title>` do HTML).
* `--id`: Identificador técnico do `imsmanifest.xml` e nome padrão do `.zip`.
* `--modo`: `button` (padrão), `quiz`, `on-open` ou `none`.
* `--quiz`: Arquivo `.json` customizado com perguntas (`title`, `minScore`, `questions`) para `--modo quiz`.
* `--nota-minima`: Nota mínima de aprovação em `%` no modo Quiz (padrão: `70`).
* `--entrada`: Caminho relativo do HTML principal dentro da pasta.
* `--manter-nome`: Preserva o nome original do HTML em vez de renomear para `index.html`.
* `--saida`: Caminho personalizado do `.zip` de saída.

---

## Padronização Institucional (APONTI Academy)

Este repositório segue a nomenclatura oficial definida pela organização `apontiacademy`:

* **Fórmula aplicada:** `[nome]-[uf]-[projeto][ano]` -> **`conversorscorm-pe-aponti26`**
  * `conversorscorm`: nome principal em minúsculas, sem espaços, acentos ou underline;
  * `pe`: sigla estadual (Pernambuco);
  * `aponti`: código da iniciativa institucional;
  * `26`: ano de referência (2026).

---

## Licença

Distribuído sob licença **MIT** ([LICENSE](./LICENSE)).

_Welcome to the criador-de-slides wiki!_

# Wiki do Projeto: Gerador Automático de Apresentações (PPTX e PDF)

Bem-vindo à Wiki do projeto **Gerador Automático de Apresentações**! Aqui você encontrará todas as informações necessárias para instalar, configurar e utilizar o script, além de dicas para personalização e contribuição.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Instalação](#instalação)
3. [Como Usar](#como-usar)
4. [Personalização](#personalização)
5. [Exemplos](#exemplos)
6. [Conversão para PDF](#conversão-para-pdf)
7. [Contribuição](#contribuição)
8. [FAQ](#faq)
9. [Roadmap](#roadmap)

---

## Visão Geral

O **Gerador Automático de Apresentações** é um script Python que converte arquivos de texto (`*.txt`) em apresentações de slides no formato **PPTX** (PowerPoint) e **PDF**. Ele foi projetado para ser altamente personalizável, permitindo que você defina fontes, cores, tamanhos e alinhamentos de acordo com suas necessidades.

### Principais Funcionalidades:
- Conversão de texto para slides.
- Tema escuro pré-configurado (fundo preto e texto branco).
- Personalização de fontes, tamanhos e alinhamentos.
- Geração automática de PPTX e PDF.
- Processamento em lote de múltiplos arquivos de texto.

---

## Instalação

### Pré-requisitos
- Python 3.x instalado.
- LibreOffice (para conversão de PPTX para PDF).

### Passos para Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/quietbytesilence/criador-de-slides.git
   cd criador-de-slides
   ```

2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

3. Certifique-se de que o LibreOffice está instalado:
   - No Linux:
     ```bash
     sudo apt install libreoffice
     ```
   - No Windows/Mac: Baixe e instale a partir do site oficial do [LibreOffice](https://www.libreoffice.org/).

---

## Como Usar

### Estrutura do Arquivo de Texto
Cada arquivo de texto (`*.txt`) deve seguir o formato abaixo:
- A primeira linha de cada bloco é o **título do slide**.
- As linhas seguintes são o **corpo do slide**.
- Blocos são separados por duas quebras de linha (`\n\n`). _Dois "Enter's"_

Exemplo (`exemplo.txt`):
```
Título do Slide 1
Este é o conteúdo do primeiro slide.
Pode ter múltiplas linhas.


Título do Slide 2
Aqui está o conteúdo do segundo slide.
Você pode por qualquer conteúdo UTF-8.
Tome cuidado com linhas demasiadamente longas, seu texto será truncado!
o ideal é 70 caracteres, a linha abaixo é exatamente isso.
=====================================================================|
Use como molde quando escrever.
```

### Executando o Script
1. Coloque os arquivos de texto na pasta do projeto.
2. Execute o script:
   ```bash
   python3 script.py
   ```
3. Os arquivos PPTX e PDF serão gerados na mesma pasta, com o mesmo nome do arquivo de texto.

---

## Personalização

No início do script, você pode personalizar as seguintes variáveis:

### Cores
```python
COR_FUNDO = RGBColor(0, 0, 0)  # Fundo preto
COR_TEXTO = RGBColor(255, 255, 255)  # Texto branco
```

### Fontes e Tamanhos
```python
FONTE_TITULO_PRINCIPAL = "Times New Roman"
TAMANHO_TITULO_PRINCIPAL = Pt(44)

FONTE_SUBTITULO = "Times New Roman"
TAMANHO_SUBTITULO = Pt(28)

FONTE_CORPO_TEXTO = "Calibri"
TAMANHO_CORPO_TEXTO = Pt(20)
```

### Alinhamentos
```python
ALINHAMENTO_TITULO_PRINCIPAL = PP_ALIGN.CENTER  # Centralizado
ALINHAMENTO_SUBTITULO = PP_ALIGN.CENTER
ALINHAMENTO_TITULO_SLIDE = PP_ALIGN.LEFT  # À esquerda
ALINHAMENTO_CORPO_TEXTO = PP_ALIGN.LEFT
```

---

## Exemplos

### Exemplo de Entrada (`exemplo.txt`)
```
Introdução
Este é um exemplo de slide de introdução.

Objetivos
- Objetivo 1
- Objetivo 2
- Objetivo 3
```

### Saída Gerada
- Um arquivo `exemplo.pptx` com dois slides.
- Um arquivo `exemplo.pdf` convertido a partir do PPTX.

---

## Conversão para PDF

O script usa o **LibreOffice** para converter o arquivo PPTX em PDF. Certifique-se de que o LibreOffice está instalado e acessível no sistema.

### Comando Usado Internamente
```bash
soffice --headless --convert-to pdf --outdir pasta_de_saida arquivo.pptx
```

---

## Contribuição

Contribuições são bem-vindas! Siga os passos abaixo para contribuir:

1. Faça um fork do repositório.
2. Crie uma branch para sua feature:
   ```bash
   git checkout -b minha-feature
   ```
3. Commit suas mudanças:
   ```bash
   git commit -m "Adicionando nova funcionalidade"
   ```
4. Envie para o repositório remoto:
   ```bash
   git push origin minha-feature
   ```
5. Abra um Pull Request.

---

## FAQ

### 1. Posso usar outras cores?
Sim, basta alterar as variáveis `COR_FUNDO` e `COR_TEXTO` no script.

### 2. Como adicionar mais de um nível de títulos?
Atualmente, o script suporta apenas um título por slide. Para adicionar subtítulos, você pode modificar o código para processar mais níveis.

### 3. Posso usar o script no Windows?
Sim, o script funciona em qualquer sistema operacional com Python e LibreOffice instalados.

---

## Roadmap

### Funcionalidades Futuras
- Adicionar suporte a Markdown (`*.md`) como formato de entrada.
- Criar uma interface gráfica (GUI) para facilitar o uso.
- Adicionar temas pré-definidos (claro, escuro, corporativo).
- Suporte para geração de gráficos e tabelas.

---

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](https://github.com/quietbytesilence/criador-de-slides/blob/main/LICENSE) para mais detalhes.


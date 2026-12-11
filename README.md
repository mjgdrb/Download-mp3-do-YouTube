---

# 🎵 MP3DOWN

Uma ferramenta em Python para download e conversão de áudios do YouTube para formato **MP3**, com opção de linha de comando (CLI) ou interface gráfica (GUI).

---

## ⚠️ Isenção de Responsabilidade (Disclaimer)

* 🚨 **Fins Educacionais:** Este software foi desenvolvido exclusivamente para fins de estudo, aprendizado de programação e backup pessoal de conteúdos aos quais o usuário já possui direito de acesso ou que estejam sob licenças livres (como *Creative Commons* ou domínio público).
* 🚨 **Direitos Autorais:** O autor não apoia, incentiva ou tolera a pirataria ou a violação de direitos autorais.
* 🚨 **Responsabilidade do Usuário:** O uso desta ferramenta é de total e exclusiva responsabilidade do usuário, cabendo a este respeitar os **Termos de Serviço** das plataformas e as leis de propriedade intelectual vigentes em seu país.

---

## 🛠️ Pré-requisitos

Para que o projeto funcione corretamente, você precisará ter os seguintes utilitários instalados no seu sistema operacional:

* **[Python](https://www.python.org/)** — Linguagem principal
* **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** — Download e extração das mídias
* **[FFmpeg](https://ffmpeg.org/)** — Processamento e conversão dos arquivos de áudio
* **[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)** — Interface gráfica moderna
---

## 📦 Dependências do Python

Instale as bibliotecas necessárias executando o comando abaixo no seu terminal:

```
pip install yt-dlp customtkinter 

```

## 🚀 Como Usar

### 🔵 Opção 1: Interface Gráfica

Ideal para quem prefere uma interface visual (em modo escuro) e deseja escolher onde salvar cada download.

1. Execute o arquivo da interface:

```

python Interface.py

```

2. Cole o link do vídeo do YouTube no campo "Insira a URL".

3. Clique em Baixar e selecione a pasta de destino na janela que será aberta.

4. Aguarde a confirmação "Download finalizado" aparecer na tela.

### 🔵 Opção 2: Linha de Comando

Rápida e direta pelo terminal. Os arquivos são salvos automaticamente em uma pasta chamada pasta_musicas (criada no mesmo diretório do script).

1. Execute o arquivo pelo terminal:

```

python Terminal.py

```

2. Cole a URL do vídeo quando solicitado e pressione Enter.

3. Aguarde a mensagem "Download finalizado!" no console.

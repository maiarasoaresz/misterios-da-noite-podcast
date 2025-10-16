# 🎙️ Podcast por IA — Mistérios & Lendas

Repositório criado para o desafio **Engenharia de Prompts (DIO)**.  
Aqui estão os **prompts**, o **roteiro** e o **áudio (placeholder)** do podcast, além de links e instruções para replicar.

> Tema escolhido: **Mistérios & Lendas Urbanas**  
> Autoria: **Maiara Santos (@maiarasoaresz)**

---

## 🧠 Objetivo
Demonstrar a aplicação prática de **Engenharia de Prompts** para gerar:
- Brief do episódio
- Roteiro com storytelling
- Narração (voz IA)
- Descrição/thumbnail
- Áudio final (inserir seu MP3 neste repositório)

---

## 📂 Estrutura
```
📦 podcast-by-ia-misterios
 ┣ 📜 README.md
 ┣ 📁 prompts/
 ┃ ┣ 01_brief.md
 ┃ ┣ 02_roteiro_prompt.md
 ┃ ┣ 03_narracao_prompt.md
 ┃ ┣ 04_thumb_prompt.md
 ┃ ┗ 05_descricao_prompt.md
 ┣ 📄 roteiro.txt
 ┣ 🎧 podcast-final.mp3   ← coloque aqui seu áudio exportado (substitua o placeholder)
 ┗ 🔗 links.txt
```

---

## 🚀 Como usar
1) **Gere o roteiro** com o prompt `prompts/02_roteiro_prompt.md`.  
2) **Gere a narração** com o texto do `roteiro.txt` (use ElevenLabs/Play.ht ou similar).  
3) **Edite o áudio** (CapCut/Audacity) e **exporte .mp3** como `podcast-final.mp3` (substitua o placeholder).  
4) **Faça o push** para o seu repositório.

### Comandos Git (exemplo)
```bash
# Clone (se já criou o repo no GitHub)
git clone https://github.com/maiarasoaresz/podcast-by-ia-misterios.git
cd podcast-by-ia-misterios

# (Se você baixou este zip, extraia os arquivos aqui dentro)
# Depois adicione, commite e faça push:
git add .
git commit -m "feat: estrutura DIO podcast IA (mistérios & lendas)"
git branch -M main
git remote add origin https://github.com/maiarasoaresz/podcast-by-ia-misterios.git
git push -u origin main
```

> Repositório base do expert:  
> https://github.com/felipeAguiarCode/prompts-for-podcast-generate-by-ia

---

## 🧩 Tecnologias sugeridas
- **IA de texto**: ChatGPT / Claude / Gemini
- **Narração IA**: ElevenLabs / Play.ht
- **Edição**: CapCut / Audacity
- **Arte/Thumb**: Canva / Figma
- **Versionamento**: Git & GitHub

---

## 📜 Licença
MIT — utilize livremente com créditos. Boa gravação e bons estudos! 😊
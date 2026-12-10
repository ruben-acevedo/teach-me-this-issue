# teach-me

Uma skill do [Claude Code](https://claude.com/claude-code) que me ensina a entender problemas e a pensar nas soluções sozinho, usando issues reais de projetos open source.

Ela não resolve a issue por mim: mostra o problema, pede que eu proponha o caminho, confirma tudo rodando o código e registra o que eu realmente aprendi.

## Como funciona

- **Método de Pólya** aplicado a uma issue real: entender → planejar → executar → olhar para trás. Uma issue por vez.
- **Concreto primeiro.** O comportamento visível (tecla por tecla) vem antes de qualquer código ou número de linha.
- **Eu proponho primeiro.** A solução só aparece depois de eu tentar.
- **Prática de recuperação.** Uma pergunta curta, respondida de memória, depois de cada conceito.
- **Provar rodando.** Quebrar o código de propósito, rodar os testes, restaurar. Até o que a documentação diz é testado.
- **Regras de bolso.** Cada ponto difícil termina com uma regra reutilizável.
- **Aulas curtas** (~10 min) em HTML, com fontes citadas, quiz com feedback imediato e uma tarefa real no fim.
- **Vídeo narrado** opcional em pt-BR, feito só com ferramentas gratuitas (Manim + edge-tts + ffmpeg). Veja [VIDEO.md](VIDEO.md).
- **Registros de aprendizado** escritos só com evidência (resposta certa, mudança funcionando), nunca só porque o assunto foi visto.

## Arquivos

- [`SKILL.md`](SKILL.md): a skill.
- [`VIDEO.md`](VIDEO.md): como gerar o vídeo narrado de uma aula.

## Instalação

```sh
git clone https://github.com/ruben-acevedo/teach-me ~/.claude/skills/teach-me
```

Depois, no Claude Code: `/teach-me`.

A skill está feita para mim: espera o workspace em `~/dev/aprendizado-open-source` (com `MISSION.md`, `NOTES.md`, `RESOURCES.md`, `learning-records/`, `lessons/`, `reference/` e `video/`) e responde em pt-BR. Para usar, ajuste o caminho e o nome em `SKILL.md`.

## Créditos

Baseada na skill [`/teach`](https://github.com/mattpocock/skills) do Matt Pocock (licença MIT), que trouxe a estrutura do workspace (missão, recursos, registros de aprendizado, aulas e referências), a zona de desenvolvimento proximal e as regras do quiz.

Melhorada em alguns pontos, a partir do que funcionou na prática:

- foco em issues reais de open source, guiado pelos quatro passos de Pólya;
- "concreto primeiro" e "eu proponho primeiro" como regras explícitas;
- toda afirmação é confirmada rodando o código, incluindo as da documentação;
- registros de aprendizado só com evidência, e um critério claro de quando a sessão termina;
- aulas com tarefa real no fim e vídeo narrado gerado com ferramentas gratuitas.

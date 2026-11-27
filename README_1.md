# 🛡️ CCST Cyber Academy

Um app de estudo gamificado que eu montei para me preparar para a certificação **Cisco Certified Support Technician (CCST) Cybersecurity**, durante o Programa Mulher Digital 2026.

Tem a mascote **Byte** (uma gata cyber), simulado, flashcards, níveis de XP e ranking. É uma página única em HTML, sem instalar nada: abre no navegador e já funciona.

> Projeto de estudo independente. Não é um material oficial da Cisco.

**👉 Demo:** `https://nayaalmeida.github.io/ccst-cyber-academy/`

---

## Como o app está organizado

- **Início:** a Byte te recebe, pergunta seu nome e passa a chamar você por ele (dá pra trocar quando quiser)
- **Estudar:** quiz por área, aleatório, rápido (20), simulado CCST (50) e flashcards
- **Pode cair:** os 5 domínios e 23 tópicos oficiais do exame, com botão de treino por domínio
- **Desempenho:** seu acerto real por domínio oficial e por área, com a meta de 70%
- **Ranking:** ranking fictício, níveis e conquistas

## O que tem dentro

- **305 questões** em 14 domínios, com explicação para cada resposta
- **35 flashcards** com os conceitos que mais caem
- **Vários modos de treino:** simulado completo, aleatório, quiz rápido (20), simulado CCST (50 questões, meta de 70%), por área, por domínio oficial e revisão só dos erros
- **Feito pra te fazer sentir especial:** seu nome aparece nas mensagens da Byte, no ranking e nos parabéns de cada nível. Quem fecha um simulado com 70% ou mais ganha um **cartão de conquista** com o próprio nome, pra baixar e compartilhar
- **Desempenho de verdade:** o app conta seus acertos e erros por área e mostra onde você está mais fraca
- **Gamificação:** 9 níveis (de Recruta a Hacker Elite), 16 conquistas, bônus de sequência de acertos e timer por questão
- **Progresso salvo** no próprio navegador (localStorage), sem cadastro e sem servidor
- **Alternativas embaralhadas** a cada rodada, para não decorar a posição do gabarito
- Fundo animado com tons mais calmos, para estudar sem cansar a vista

## Domínios cobertos

Conceitos de Segurança · Ataques de Rede · Criptografia e Proteção · Segurança de Rede · Wireless e Acesso Seguro · Ferramentas de Segurança · Conformidade e Regulamentações · Resposta a Incidentes · Gestão de Riscos e Políticas · Endpoint Windows e Linux · Segurança em Nuvem e Sistemas · Monitoramento e SOC · ACLs e Cisco IOS · Conceitos de Rede

## De onde vieram as questões

Eu li o material do programa e transformei em questões de resposta única:

- apostila de preparação do CCST (a maior parte do banco)
- quizzes e Kahoots das aulas (monitoramento, IPv4/ACLs, redes básicas)
- questões que escrevi eu mesma para completar os temas

Cada questão mostra de onde veio (ex.: "Apostila Q134", "Kahoot ACLs"). As que escrevi eu mesma aparecem como **Autoral, sem gabarito oficial**.

## Como usar

**Online:** abra o link da demo acima.

**Local:**

```bash
git clone https://github.com/nayaalmeida/ccst-cyber-academy.git
cd ccst-cyber-academy
# abra o index.html no navegador
```

## Tecnologias

HTML, CSS e JavaScript puro (sem framework). Animação de fundo com Canvas 2D e CSS, persistência com localStorage.

## Sobre os domínios oficiais

A aba "Pode cair" segue a lista de domínios e tópicos do exame CCST Cybersecurity (100-160). A Cisco não divulga o peso de cada domínio, então o app não mostra porcentagem de "quanto cai". Confira sempre o guia oficial da Cisco.

## Observações

- O ranking é **fictício**: os outros jogadores são só para dar motivação. Só o seu XP é real.
- O progresso fica salvo apenas no navegador que você usa. Se limpar os dados do navegador, ele zera.

## Quer adicionar questões?

Todas ficam em uma lista no `index.html`, neste formato:

```js
{d:"Domínio", q:"Enunciado", o:["A","B","C","D"], a:1, e:"Explicação", dif:0}
```

`a` é o índice da resposta certa (começa em 0) e `dif` vai de 0 (fácil) a 2 (difícil).

---

Feito por **Aynoã Almeida** · [LinkedIn](https://linkedin.com/in/aynoa-almeida) · [GitHub](https://github.com/nayaalmeida)

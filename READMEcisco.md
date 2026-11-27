# 🛡️ CCST Cyber Academy

Um app de estudo gamificado que eu montei para me preparar para a certificação **Cisco Certified Support Technician (CCST) Cybersecurity**, durante o Programa Mulher Digital 2026.

Tem simulado, flashcards, níveis de XP e ranking. É uma página única em HTML, sem instalar nada: abre no navegador e já funciona.

> Projeto de estudo independente. Não é um material oficial da Cisco.

**👉 Demo:** `https://nayaalmeida.github.io/ccst-cyber-academy/`

---

## O que tem dentro

- **305 questões** em 14 domínios, com explicação para cada resposta
- **35 flashcards** com os conceitos que mais caem
- **Vários modos de treino:** simulado completo, aleatório, quiz rápido (20), simulado CCST (50 questões, meta de 70%), por domínio e revisão só dos erros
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

Cada questão nova mostra de onde veio (ex.: "Apostila Q134", "Kahoot ACLs").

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

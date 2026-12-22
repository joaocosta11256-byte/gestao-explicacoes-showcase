# Gestão de Explicações

[English](README.md) · **Português**

Uma aplicação web que uma explicadora usa para gerir as suas aulas: calendário semanal, presenças e pagamentos. Desenhei-a e programei-a sozinho, como gestor de produto e como programador.

Este repositório apresenta o projeto. A app é privada, por isso não há aqui código nem demonstração pública. Todos os nomes e valores nas imagens são fictícios.

![Calendário semanal com aulas de grupo e individuais](imagens/marcar-aula.png)

## O problema

Uma explicadora dá aulas a grupos e a alunos individuais, em dias diferentes e com preços por hora diferentes. Saber quem veio, quem faltou e quem ainda deve dinheiro era feito em papel ou de cabeça.

Ela não tem conhecimentos técnicos e trabalha só num PC. Isso definiu toda a app: poucos ecrãs, botões grandes, linguagem simples e sempre um próximo passo claro.

## O que faz

> **Sobre o idioma:** a app real está em português. Nas imagens aparece em inglês porque a traduzi só para esta demonstração.

### Marcar aulas que se repetem

Carrega-se num espaço vazio, escolhe-se o grupo e os alunos entram sozinhos. Uma aula pode repetir-se todas as semanas. A imagem no topo mostra o resultado.

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/50d648fd-44c4-4dae-9cec-06b6b39db4f2

</details>

### Registar faltas e convidados

Todos começam como presentes, e ela tira o visto a quem faltou. Um aluno de outro grupo pode vir a uma só aula e paga o seu próprio preço por hora. Os alunos procuram-se pelo nome, numa lista organizada por grupo.

![Uma aula com uma falta e um aluno convidado](imagens/faltas-e-convidados.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/dee5c3d5-0865-4359-81f2-3b3fdf17c633

</details>

### Mudar uma semana ou todas as seguintes

Quando uma aula que se repete muda de dia ou de hora, a app pergunta se é só nesta semana ou também nas próximas. As aulas passadas ficam como estavam.

![A app pergunta se a mudança é só para esta semana ou também para as próximas](imagens/esta-e-proximas.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/fcb7e393-1542-4374-adac-38208f666f1c

</details>

### Confirmar que a aula aconteceu

Uma aula só conta para o que os alunos devem depois de ser marcada como dada. As aulas passadas que ainda estão à espera aparecem num aviso no topo de todas as páginas.

![Ver quem veio antes de marcar a aula como dada](imagens/aulas-por-confirmar.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/74c33a32-c0cb-4ae7-a67a-5fece3bec621

</details>

### Registar um pagamento

Um pagamento cobre aulas inteiras, escolhidas entre as que estão por pagar. O total acompanha a escolha, por isso não há nenhum valor para escrever.

![Escolher as aulas que um pagamento cobre](imagens/registar-pagamento.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/bfd96c90-4e53-4161-b861-725e27de711a

</details>

### Ver a conta de cada aluno

A ficha do aluno mostra quanto deve, as aulas por pagar em cada mês e os pagamentos recebidos.

![Ficha do aluno com o valor em dívida e os pagamentos recebidos](imagens/ficha-do-aluno.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/f2c2b244-bf47-42ff-81dd-93189833885e

</details>

### Ver quem deve o quê

A página de finanças mostra o total a receber, o que entrou este mês, quem deve e os últimos pagamentos.

![Página de finanças com os totais e a lista de quem deve](imagens/financas.png)

<details>
<summary>Ver o vídeo</summary>

https://github.com/user-attachments/assets/f32c2602-f36b-4bea-8e54-4c5c2cb61864

</details>

## Como se liga tudo

```mermaid
flowchart LR
    B["Browser<br/>app instalável"] --> C["Cloudflare<br/>alojamento estático"]
    B --> S
    subgraph S["Supabase"]
        A["Login Google<br/>por convite"]
        D["Postgres<br/>regras de acesso"]
    end
    G["GitHub Actions"] -->|"verifica e publica"| C
    G -->|"backups encriptados"| S
```

Não tenho nenhum servidor próprio para manter. O browser fala com o Supabase, e é a base de dados que decide o que cada pessoa pode ler e alterar.

## Decisões técnicas

### Dinheiro

- **O que um aluno deve é calculado, nunca guardado.** É a soma das aulas em que esteve e que ainda não pagou. Sem um saldo guardado, não há um segundo número que possa deixar de bater certo com o primeiro.
- **O preço fica fixado quando a aula é marcada como dada.** Mudar mais tarde o preço por hora de um aluno não altera as aulas passadas.
- **Os pagamentos cobrem aulas concretas.** A base de dados calcula o valor a partir das aulas escolhidas e recusa pagar a mesma aula duas vezes. Ninguém pode ficar com dinheiro adiantado.
- **As operações críticas ou acabam por inteiro ou não mudam nada.** Registar um pagamento ou marcar uma aula como dada corre num único passo na base de dados, por isso uma falha de ligação não deixa nada a meio.

### Calendário

- **Uma aula que se repete é guardada como uma regra.** Uma semana só é gravada à parte quando é alterada ou dada. O calendário pode avançar o que for preciso sem criar centenas de aulas futuras.

### Segurança e privacidade

- **O login é por convite, com o Google.** Quem não foi convidado não consegue criar conta, e não tenho palavras-passe para guardar.
- **As regras de acesso estão na base de dados.** Esconder um botão não é proteção. Quem não tem autorização não lê nem altera dados, mesmo que contorne a interface.
- **Testei a app como um atacante sem conta**, a tentar ler e escrever dados diretamente.
- **Os cabeçalhos de segurança** limitam o que a página pode carregar e impedem que outros sites a incorporem. A app também pede aos motores de busca que não a indexem.

### Qualidade e operação

- **Cada mudança passa por uma pipeline**: formatação, lint, verificação de tipos, testes unitários, análise estática de segurança e procura de segredos expostos. A auditoria de dependências corre como aviso.
- **A base de dados também é testada.** Cada execução cria uma base de dados nova, de raiz, e verifica os acessos, as aulas e os pagamentos.
- **Só é publicada uma versão que passe**, automaticamente, com a lista de todos os componentes que inclui (um SBOM).
- **Os backups não custam nada.** O plano gratuito não os tem, por isso uma tarefa agendada exporta a base de dados todas as semanas, encripta-a e guarda-a durante 90 dias. Outra, diária, evita que o projeto seja pausado por falta de uso.

### Interface

- **Instala-se como uma aplicação do computador** e atualiza-se sozinha.
- **Há 24 cores à escolha para os grupos.** Um teste automático confirma que o texto branco se lê bem em cada uma.
- **Cada componente tem o seu SCSS Module**, o que separa a estrutura do aspeto.

### Vídeos de demonstração

- **Os vídeos de demonstração são gravados por um script** que usa a app com dados fictícios. Bloqueia qualquer pedido que não seja local, por isso não podem aparecer dados reais. Quando a interface muda, voltam a gravar-se com um comando.

## Stack

| Área | Ferramentas |
|---|---|
| Interface | React 19, TypeScript, Vite, SCSS Modules, Radix UI |
| Dados no browser | TanStack Query, Zod, date-fns |
| Base de dados e login | Supabase (Postgres, login Google) |
| Testes | Vitest, testes de base de dados em SQL |
| Pipeline | GitHub Actions, Semgrep, Gitleaks |
| Alojamento | Cloudflare |
| Vídeos de demonstração | Playwright, FFmpeg |

## O que aprendi

- **Desenhar para quem vai usar.** Para quem não tem conhecimentos técnicos, uma frase clara e um botão óbvio valem mais do que outra opção.
- **Ser gestor de produto e programador obriga a decidir antes de programar.** Uma versão inicial permitia pagamentos adiantados. Ninguém os tinha pedido, e tornavam tudo mais difícil de explicar. Tirá-los simplificou a app e os dados.
- **As regras do dinheiro devem estar na base de dados.** A interface ajuda a evitar enganos. A base de dados torna-os impossíveis.
- **Um projeto de uma só pessoa pode ter uma pipeline a sério.** As ferramentas gratuitas chegaram para verificações de segurança, testes de base de dados, publicação automática e backups encriptados.
- **Automatizar a demonstração compensou.** Os vídeos repetem-se quando for preciso e nunca tocam em dados reais.

## Direitos

© 2026 [João Costa](https://github.com/joaocosta11256-byte). Todos os direitos reservados. Podes ler e partilhar o link. Pergunta-me antes de reutilizar textos, imagens ou vídeos.

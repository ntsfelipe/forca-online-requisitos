# Requisitos do Sistema — Jogo da Forca Online

## 1. Visão Geral

Este documento define os requisitos de software para um jogo da forca online.  
O objetivo do sistema é permitir que usuários joguem partidas individuais ou multiplayer através de uma aplicação web.

---

## 2. Requisitos Funcionais

### RF01 - Criação de Partida
O sistema deve permitir que um usuário crie uma nova partida.

### RF02 - Entrada em Partida
O sistema deve permitir que outro jogador entre em uma partida existente.

### RF03 - Escolha da Palavra
O sistema deve permitir que o jogador responsável selecione uma palavra secreta.

### RF04 - Tentativas
O sistema deve permitir que jogadores tentem adivinhar letras da palavra.

### RF05 - Exibição do Progresso
O sistema deve exibir a palavra com letras corretas e espaços ocultos.

### RF06 - Controle de Erros
O sistema deve limitar o número de tentativas incorretas.

### RF07 - Condição de Vitória
O sistema deve finalizar a partida quando a palavra for completada.

### RF08 - Condição de Derrota
O sistema deve finalizar a partida quando o número máximo de erros for atingido.

### RF09 - Multiplayer Online
O sistema deve permitir partidas multiplayer em tempo real.

---

## 3. Requisitos Não Funcionais

### RNF01 - Performance
O sistema deve carregar em menos de 2 segundos em conexões padrão.

### RNF02 - Disponibilidade
O sistema deve estar disponível 99% do tempo durante uso.

### RNF03 - Usabilidade
A interface deve ser simples e intuitiva para novos usuários.

### RNF04 - Compatibilidade
O sistema deve funcionar nos principais navegadores modernos (Chrome, Firefox e Edge).

### RNF05 - Responsividade
O sistema deve ser utilizável em desktop e dispositivos móveis.

### RNF06 - Segurança
As partidas multiplayer devem validar as entradas dos usuários para evitar dados inválidos.

---

## 4. Considerações Finais

Este documento poderá ser atualizado conforme novas funcionalidades forem definidas.

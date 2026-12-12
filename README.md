# Amigo Secreto — Seven Hub 2026

Site estático (um único `index.html`) para o sorteio do amigo secreto da confraternização 2026 da Seven Hub.
Não usa servidor nem banco de dados.

## Como usar

1. Abra `https://<usuario>.github.io/amigo-secreto-seven-hub/#admin` **no computador ou celular do organizador**.
2. Confira os dados do evento e cole a lista de participantes, uma pessoa por linha:
   `Nome completo; (94) 99999-9999` (também aceita colar duas colunas do Excel).
3. Clique em **Realizar sorteio**.
4. Envie a cada pessoa o link individual pelo botão **WhatsApp**.
5. Baixe o **CSV de backup** e guarde em local seguro.

## Regras implementadas

- Mínimo de 2 participantes; nomes e telefones não podem se repetir (telefone comparado já normalizado).
- Aceita celular brasileiro com DDD (11 dígitos), com ou sem +55, espaços, hífen ou parênteses.
- Sorteio com `crypto.getRandomValues` (sem `Math.random`), permutação sem autossorteio
  e sem destinatário repetido.
- O resultado de cada pessoa vai criptografado (AES-GCM) no próprio link, depois do `#`,
  então nunca é enviado a servidor algum. Cada link só mostra o resultado daquela pessoa.

## Limitações (modelo de confiança simplificado, evento interno)

- O sorteio fica salvo só no navegador do organizador (localStorage). **Faça o backup em CSV.**
- Links enviados não podem ser cancelados. Refaça o sorteio só antes de enviar os links.
- Quem tiver acesso ao link de outra pessoa vê o resultado dela.

## LGPD

Nomes e telefones não ficam no repositório nem em servidor. Depois do evento, apague o CSV
de backup e limpe os dados do site no navegador do organizador (botão "Refazer sorteio" ou limpar dados do site).

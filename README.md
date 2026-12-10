# Sorteio do salão de festas: Natal e Ano Novo
**Condomínio Grand Space Alto da Lapa · dezembro de 2026**

Este repositório guarda o código completo da página usada no sorteio das reservas do salão de festas para o Natal (24 e 25/12) e o Ano Novo (31/12 e 01/01). Ele foi publicado para que qualquer morador possa conferir como o sorteio funciona.

A página é um único arquivo, [`index.html`](index.html), que roda no navegador. Ela não envia nem recebe dados de nenhum servidor.

> Esta página mostra as 3 unidades inscritas (só bloco e apartamento, sem nomes nem contatos). **O resultado oficial é o do sorteio gravado em vídeo.**

## Quem pode sortear valendo

Qualquer pessoa pode abrir a página. O botão de sorteio valendo aparece bloqueado (🔒) para quem não está logado. Ligando o **modo teste**, a tela ganha a faixa amarela "MODO TESTE · NÃO VALE" e libera sorteios de teste, quantos a pessoa quiser.

Só a administração, depois de entrar com a senha (botão "Entrar (administração)"), consegue fazer o sorteio valendo. Nesse caso aparece o selo verde "Administração conectada". A senha não está no código: o código guarda apenas uma "impressão digital" dela (`SENHA_HASH`, PBKDF2-SHA256 com 600 mil rodadas), da qual não dá para voltar à senha.

## Resultado fixado

Depois do sorteio oficial, a administração clica em "Subir resultado oficial" e a própria página grava o registro completo no GitHub. A chave de acesso que permite essa gravação está no código apenas cifrada com a senha da administração (`TOKEN_CIFRADO`, AES-GCM), e só consegue alterar este repositório. O registro completo (unidades inscritas, data e hora de cada sorteio, vencedor, lista de espera e os testes feitos antes) fica no arquivo [`resultado.json`](resultado.json). Quando esse arquivo existe, a página mostra o resultado oficial para todo mundo, com o selo "Resultado oficial fixado". O [histórico de alterações do arquivo](https://github.com/MuriloBarbelli/sorteio-salao-grandspace/commits/main/resultado.json) mostra quando ele foi publicado e prova que não foi alterado depois.

## Onde está o sorteio

O sorteio acontece em três funções curtas no `index.html`, entre as [linhas 345 e 361](index.html#L345-L361):

```js
/* ---------- aleatoriedade: inteiro uniforme em [0, n) sem viés ---------- */
function aleatorio(n) {
  const lim = Math.floor(0x100000000 / n) * n;   // descarta a sobra que favoreceria os primeiros
  const r = new Uint32Array(1);
  do crypto.getRandomValues(r); while (r[0] >= lim);
  return r[0] % n;
}
function embaralhar(lista) {
  const a = [...lista];
  for (let i = a.length - 1; i > 0; i--) { const j = aleatorio(i + 1); [a[i], a[j]] = [a[j], a[i]]; }
  return a;
}
// A função usada no sorteio oficial E nos testes.
function sortearVencedor(aptos) {
  const vencedor = aptos[aleatorio(aptos.length)];
  return { ganhador: vencedor, suplentes: embaralhar(aptos.filter(id => id !== vencedor)) };
}
```

### O que cada parte garante

1. **`crypto.getRandomValues`** é o gerador aleatório criptográfico do navegador, o mesmo usado para criar senhas e chaves de segurança. Ele não depende do relógio nem de uma "semente" escolhida por alguém. Veja a [documentação oficial](https://developer.mozilla.org/pt-BR/docs/Web/API/Crypto/getRandomValues).
2. **A linha do `lim`** elimina um viés pequeno, mas real. O gerador produz números de 0 a 4.294.967.295. Se esse intervalo não se divide exatamente pelo número de unidades, as primeiras unidades da lista teriam uma chance minimamente maior. Por isso os números da "sobra" são descartados e sorteados de novo. Assim cada unidade tem **exatamente 1/n** de chance.
3. **`sortearVencedor`** escolhe o vencedor e embaralha os demais para formar a lista de espera. O embaralhamento usa o algoritmo de Fisher-Yates, padrão para embaralhar sem viés.
4. **O código não tem nenhum nome, peso ou regra por unidade.** Ele recebe a lista de unidades inscritas e devolve uma delas ao acaso.

A roleta que aparece na tela é só animação. O vencedor já foi sorteado no clique, e a roleta passa o mesmo número de vezes por cada unidade antes de parar nele.

## Como conferir você mesmo

1. Baixe o arquivo `index.html` e a pasta `assets`, e abra o `index.html` no navegador.
2. Clique em **Testar sistema**, no canto inferior direito da tela.
3. Rode o **teste de equilíbrio com unidades fictícias**. Ele usa a mesma função `sortearVencedor` 100.000 vezes e mostra quantas vezes cada unidade ganhou. Com 10 unidades, cada uma deve ficar perto de 10%.
4. Em **Código-fonte**, a página mostra o próprio código que está rodando, com o trecho do sorteio destacado.

## Regras do sorteio

- Uma inscrição por unidade. Em envios duplicados, vale o último.
- Reserva única por data: Natal (24 e 25/12) e Ano Novo (31/12 e 01/01), com a taxa de uso do Regulamento Interno.
- Chance igual para todas as unidades inscritas na data. Com um único inscrito, a reserva é confirmada sem sorteio.
- Os demais inscritos formam a lista de espera, na ordem sorteada.

---
A Administração · Sindicompany

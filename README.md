# Macrofood PNG

Ferramenta web independente para pesquisar fotos de embalagens de produtos alimentícios e preparar PNGs para os encartes da Macrofood.

## Publicar com GitHub Pages

1. Abra **Settings** neste repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch **main** e a pasta **/(root)** e clique em **Save**.
5. Aguarde o GitHub publicar o site. O endereço ficará no formato:
   https://deliverymacrofood-wq.github.io/macrofood-png/

## Como funciona

- Pesquisa produtos cadastrados no Open Food Facts.
- Mostra fotos reais de embalagens disponíveis na base.
- Mantém as pesquisas recentes no navegador.
- Tenta remover fundos claros conectados às bordas da imagem e exportar PNG transparente.

## Limitações importantes

- Nem todos os produtos ou marcas estão cadastrados no Open Food Facts.
- A remoção de fundo é automática e simples: funciona melhor em fundos brancos ou claros e pode apagar partes claras da embalagem ou deixar halos. Sempre confira o PNG antes de usar.
- Algumas imagens podem bloquear edição por regras de origem do servidor; nesses casos, use **Abrir foto original**.
- A busca e as imagens dependem de conexão com a internet e dos serviços externos.
- O site não gera imagens com IA diretamente. Para isso seria necessária uma integração segura com um serviço de geração de imagens; não coloque chaves privadas de API no código público do navegador.

## Privacidade

O histórico de buscas fica salvo somente no armazenamento local do navegador utilizado. As consultas são enviadas ao Open Food Facts para localizar produtos.

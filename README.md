# Portfólio Web — Luiza Aquino

Portfólio dinâmico desenvolvido do zero (sem construtores de site) com **HTML5, CSS3, JavaScript e Bootstrap 5**, como atividade final do 4º bimestre (Senac Nações Unidas — Tecnologia da Informática).

## Seções
Apresentação pessoal · Áreas do Conhecimento (4) · Tendências Tecnológicas (4) · Galeria de Projetos · Contato.

## Como executar
Abra o arquivo `index.html` no navegador (ou use a extensão Live Server no Visual Studio Code). As imagens ficam na pasta `Imagens/`.

## Automação do formulário (Etapa 2.2)
Ferramenta escolhida: **FormSubmit** (https://formsubmit.co).

**Por que o FormSubmit?** Funciona apenas com HTML/JavaScript (sem servidor próprio), é gratuito, não exige cadastro nem senha no código e envia cada mensagem do formulário direto para o meu e-mail (**lu12335lu@gmail.com**).

**Como ativar (só uma vez):**
1. Publique o portfólio na internet (ex.: GitHub Pages, Netlify) ou abra com o Live Server do VS Code. O envio não funciona abrindo o arquivo com dois cliques (`file://`).
2. Envie uma mensagem de teste pelo formulário de Contato.
3. O FormSubmit manda um e-mail de **ativação** para lu12335lu@gmail.com — abra e clique em **"Activate Form"** (veja também a caixa de spam).
4. Pronto: a partir daí, toda mensagem enviada pelo portfólio chega no e-mail.

O endereço de destino fica na constante `EMAIL_DESTINO` no `index.html`.
Ao enviar, a mensagem é salva no LocalStorage **e** enviada ao e-mail pelo FormSubmit.

## Área administrativa oculta (testar o CRUD)
1. Abra o portfólio e acrescente **`#admin`** no final do endereço (exemplo: `index.html#admin`) e pressione Enter.
2. No primeiro acesso, o sistema injeta automaticamente **20 registros de teste** no LocalStorage.
3. No painel é possível:
   - **Criar**: botão "Nova mensagem";
   - **Ler**: tabela com todas as mensagens;
   - **Atualizar**: ícone de lápis em cada linha;
   - **Deletar**: ícone de lixeira em cada linha.
4. O botão "Restaurar 20 registros de teste" recria os dados de validação.

Os dados ficam em JSON na chave `mensagens_portfolio` do LocalStorage.

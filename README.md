# CHRISTIAN | Classificador de Imagens

Aplicação web estática para classificação de imagens em tempo real usando webcam no navegador, TensorFlow.js e modelos exportados pelo Teachable Machine.

## Visão geral

O projeto fornece uma interface simples para:

- informar a URL de um modelo publicado no Teachable Machine;
- carregar o modelo diretamente no navegador;
- ativar a webcam do usuário;
- exibir as probabilidades de cada classe em tempo real.

Tudo roda no cliente, sem backend.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript puro
- Bootstrap 5
- Bootstrap Icons
- TensorFlow.js
- Teachable Machine Image Library

## Estrutura do projeto

```text
.
├── index.html
└── README.md
```

## Como usar

1. Exporte um modelo de imagem no Teachable Machine.
2. Publique ou obtenha a URL base gerada pelo modelo.
3. Abra o arquivo `index.html` no navegador.
4. Cole a URL do modelo no campo indicado.
5. Clique em "Ativar Câmera & Iniciar".
6. Autorize o acesso à webcam quando o navegador solicitar.

## Formato esperado da URL do modelo

Use a URL base do modelo, por exemplo:

```text
https://teachablemachine.withgoogle.com/models/SEU_MODELO/
```

O projeto monta automaticamente os arquivos:

- `model.json`
- `metadata.json`

## Execução local

Como o projeto acessa câmera e faz carregamento de arquivos remotos, o ideal é executá-lo a partir de um servidor local simples, em vez de abrir o arquivo diretamente via `file://`.

Exemplo com Python:

```bash
python3 -m http.server 8000
```

Depois, abra:

```text
http://localhost:8000
```

## Requisitos

- navegador moderno com suporte a webcam;
- conexão com a internet para carregar bibliotecas via CDN;
- permissão de câmera concedida pelo usuário;
- modelo do Teachable Machine acessível publicamente.

## Funcionalidades atuais

- interface responsiva com status visual;
- carregamento dinâmico do modelo a partir de URL;
- ativação e parada da webcam;
- exibição de predições por classe com barras de progresso;
- mensagens visuais para erro e sucesso.

## Observações

- Se a URL do modelo estiver incorreta, o carregamento falhará.
- Se a câmera estiver bloqueada no navegador, a classificação não será iniciada.
- O desempenho depende do dispositivo, da câmera e do modelo utilizado.

## Autor

Desenvolvido por CHRISTIAN RAFAEL GONÇALVES MENDES.
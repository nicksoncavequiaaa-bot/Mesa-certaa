# Mesa Certa · Sistema de Reservas de Restaurante

Website com HTML, CSS e JavaScript próprios, desenvolvido para a disciplina FACET-SNP-319 · Introdução ao Desenvolvimento Web (2026.2 · T01 · UNEMAT).

## Objetivo e público

O Mesa Certa permite que clientes de um restaurante reservem uma mesa informando data, horário e número de pessoas. O site também mostra a proposta do restaurante e destaques do cardápio. O público-alvo são clientes que querem garantir um lugar sem precisar ligar.

## Integrantes e contribuições

| Integrante | Contribuição |
|------------|--------------|
| [Nome 1]   | Estrutura HTML, cabeçalho e navegação |
| [Nome 2]   | CSS: layout com Flexbox e Grid, responsividade e impressão |
| [Nome 3]   | JavaScript: validação, cadastro e cancelamento de reservas |

Ajuste a tabela conforme a divisão real do grupo.

## Estrutura de arquivos

```
mesa-certa/
├── index.html      Página principal
├── css/
│   └── style.css   Estilos externos (layout, responsividade, impressão)
├── js/
│   └── main.js     Funcionalidade de reserva
├── img/
│   └── mesa.svg    Ilustração da seção principal
└── README.md
```

## Funcionalidade JavaScript

O formulário "Faça sua reserva" valida os campos (nome, e-mail, data, horário e número de pessoas) e mostra as mensagens de erro na própria página. Ao confirmar, a reserva é adicionada à lista "Minhas reservas" com um número de protocolo. Cada reserva pode ser cancelada pelo botão correspondente.

## Como abrir o website

1. Baixe ou clone o repositório.
2. Mantenha a estrutura de pastas como está.
3. Abra o arquivo `index.html` em um navegador (Chrome, Firefox, Edge ou Safari).

Não é necessário servidor, banco de dados ou instalação de dependências. As reservas ficam na memória da página e são perdidas ao recarregá-la.

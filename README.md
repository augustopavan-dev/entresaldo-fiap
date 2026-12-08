# EntreSaldo · Resumo do planejamento

Implementação da primeira tela do protótipo da Fase 2 do projeto Fintech da FIAP. A visão geral apresenta o plano demonstrativo de Marina Costa entre 12 de outubro e 11 de novembro de 2026.

## Abrir a tela

Extraia todo o ZIP e abra `index.html` em um navegador atualizado. HTML, CSS e recursos vetoriais estão no projeto. A visualização funciona offline e dispensa servidor, instalação e JavaScript.

## Dados do plano

| Data | Movimento | Saldo previsto |
| --- | --- | --- |
| 12 out | Saldo próprio | R$ 2.000,00 |
| 14 out | Aluguel de R$ 1.400,00 | R$ 600,00 |
| 22 out | Salário de R$ 3.000,00 | R$ 3.600,00 |
| 6 nov | Fatura de R$ 1.800,00 | R$ 1.800,00 |
| 11 nov | Encerramento da projeção | R$ 1.800,00 |

A margem é o maior valor entre zero e a diferença entre o menor saldo previsto e o piso de caixa. No exemplo, R$ 600,00 menos R$ 300,00 resultam em R$ 300,00 de margem. A receita incerta do freelance fica fora da projeção.

## Organização

- `index.html` contém a única tela e os detalhes ilustrativos acessíveis por controles nativos HTML.
- `css/tailwind.css` reúne o Preflight e utilidades da distribuição Tailwind CSS 2.2.19, incluindo grade, espaçamentos e responsividade.
- `css/estilos.css` define as cores, tipografia, cartões e apresentação móvel.
- `assets/` reúne a marca e as duas versões do gráfico.
- `licencas/` contém as licenças da distribuição CSS.

No celular, o menu lateral se recolhe e os painéis passam a uma coluna. Os atalhos exibem informações da demonstração sem gravar lançamentos nem conectar contas bancárias.

# Bem-vindo ao Genetic Algorithm Continuos (GAC) wiki!
[Wiki english](https://github.com/lcad9/job-shop-schedule-galib/wiki)

Este repositório tem o objetivo de permitir que o projeto seja compartilhado para que as partes interessadas tenham acesso de maneira prática e que sempre tenham material atualizado. Isso (ainda em atualização)

## Sobre o que é esse projeto?
Este projeto é um código-fonte para uma nova abordagem para o problema de agendamento da oficina ([JSSP](https://en.wikipedia.org/wiki/Job_shop_scheduling)) apresentado neste [capítulo do livro](https://link.springer.com/chapter/10.1007%2F978-3-030-28957-7_35)

## Resumo do projeto
Neste trabalho, um procedimento genético baseado em eventos para a criação de cronogramas ativos parametrizados é proposto para resolver o agendamento clássico da oficina, modelado como um problema de otimização contínua. Em vez de trabalhar com valores de prioridades, o algoritmo genético define valores de tempos de atraso, enquanto as prioridades são determinadas com base na regra Last In First Out. A hipótese é que qualquer atraso deve terminar quando a tarefa prioritária chegar à máquina. O planejador é aplicado em uma abordagem híbrida para resolver o planejamento, que é um conhecido problema de otimização combinatória NP-difícil. Após a criação de um planejamento inicial, ele é refinado por uma pesquisa local e usado como semente em uma fase final de otimização, na qual é usada uma codificação genética binária indireta para induzir permutações e gerar novas soluções. Os resultados preliminares de um conjunto de instâncias padrão da literatura validam a eficácia da abordagem proposta.

## Como posso executar este código?
O projeto foi desenvolvido originalmente em [IDE CODEBLOCKS](http://www.codeblocks.org/) usando [C++](https://pt.wikipedia.org/wiki/C%2B%2B) como linguagem de programação principal. E usa o [GAlib](http://lancet.mit.edu/ga/) como uma biblioteca de otimização.

## Compilando a Galib
Este projeto usa o GAlib como uma biblioteca genérica para o algoritmo genético; portanto, primeiro verifique se a biblioteca está compilada no seu computador. Depois disso, você deve ter adicionado GAlib.a ao projeto.

No CodeBlocks, você deve ir para: **Opção de projeto -> Opções de compilação -> Clique em Depuração da opção -> guia Configurações do vinculador -> Adicionar -> OK**
Portanto, você pode clicar no compilador para confirmar que está tudo bem em executar.

## O que é preciso para contribuir?
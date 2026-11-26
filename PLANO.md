# Vida Ativa: plano do site

## 1. A ideia
Um site simples para a pessoa descobrir, em poucos minutos, como começar a se exercitar e organizar a alimentação.
Ela informa peso e altura, vê a faixa do IMC, responde três perguntas e recebe as metas diárias de água, calorias e proteínas, o treino da semana e uma tabela de alimentação pensados para o objetivo dela.

Nome: **Vida Ativa**. Rodapé: *Desenvolvido por Patricio, 3B*.

## 2. Para quem é
Para quem nunca treinou, parou faz tempo ou quer um ponto de partida. Usado em um notebook
com tela sensível ao toque, sem precisar de cadastro.

## 3. Interface humanizada e direção visual
- **Zero estética de IA.** Sem gradientes neon, sem rótulos em CAIXA ALTA espaçada, sem ícones decorativos soltos, sem jargão corporativo e sem sombras pesadas.
- **Paleta 100% clara em OKLCH e símbolo do SUS.** Todo o site, incluindo a barra lateral, usa o modo claro (`color-scheme: light`) com superfícies luminosas (`#F4F7FA` e cartões `#FFFFFF`), tinta escura `#142233`, azul institucional `#1659A2` e verde saúde `#157347`. O símbolo vetorial do SUS aparece tanto na marca do menu quanto no ícone da aba do navegador.
- **Grade assimétrica em tela cheia.** Na aba IMC, layout `5fr 7fr` que encaixa entrada de dados, resultado do IMC, faixas e perguntas de "Por onde começar" na primeira dobra de um notebook `1366×768` sem desperdício de espaço.
- **Tipografia e leitura direta.** Números tabulares (`tabular-nums`) para alinhar medidas, pesos, séries e calorias; raios concêntricos (`16 px` externo e `10 px` interno); zero animações para máxima fluidez.
- **Escrita direta ao ponto.** Frases curtas e naturais em português claro, botões com verbos que descrevem exatamente a ação e dicas práticas sem rodeios.
- **Feedback imediato.** Ao mudar uma resposta, o resumo ao lado atualiza na hora.

## 4. Telas
O site tem duas abas no menu lateral (ou no topo, em telas estreitas):

1. **IMC.** Peso e altura, resultado com escala, faixas do IMC.
   Logo abaixo está **Por onde começar**, já preenchido a partir do IMC.
   O botão **Ver meu treino na semana** leva para a aba Exercícios.
2. **Exercícios.** Estruturada inteiramente em formato de tabelas com linhas horizontais e verticais separando cada conteúdo: **Tabela de metas diárias** (Água por dia, Calorias diárias e Proteínas por dia), seguida pela **Tabela de treinos sugeridos** da semana e, logo abaixo, pela **Tabela de alimentação sugerida** com refeições, metas por refeição, opções de pratos separadas por linhas e dicas expansíveis.

A aba Peso foi removida desta versão.

## 5. Pré-seleção pelo IMC
Ao calcular o IMC, o site sugere respostas iniciais. A pessoa pode mudar qualquer uma.

| IMC | Experiência sugerida | Objetivo sugerido |
|---|---|---|
| Abaixo de 18,5 | Já treinei um pouco | Ganhar massa muscular |
| De 18,5 a 24,9 | Já treinei um pouco | Ganhar saúde e disposição |
| De 25 a 29,9 | Nunca treinei | Emagrecer |
| 30 ou mais | Nunca treinei | Emagrecer |

## 6. As perguntas de "Por onde começar"
- **Experiência:** nunca treinei / já treinei um pouco / treino há alguns meses.
- **Objetivo:** ganhar massa muscular / emagrecer / ganhar saúde e disposição.
- **Onde treina:** em casa / na academia.

A resposta de experiência define o nível. "Nunca treinei" e "já treinei um pouco" usam
exercícios mais simples. "Treino há alguns meses" usa exercícios mais desafiadores.

## 7. Como o treino da semana é montado
Cada objetivo tem uma divisão própria em 5 dias. Os focos são nomes técnicos de grupos musculares.

**Ganhar massa muscular**
| Dia | Foco |
|---|---|
| 1 | Peitoral e ombro |
| 2 | Dorsal e bíceps |
| 3 | Quadríceps e posteriores |
| 4 | Peitoral, tríceps e core |
| 5 | Dorsal e quadríceps |

**Emagrecer**
| Dia | Foco |
|---|---|
| 1 | Pernas e cardio |
| 2 | Peitoral e core |
| 3 | Cardio |
| 4 | Dorsal e core |
| 5 | Corpo todo |

**Ganhar saúde e disposição**
| Dia | Foco |
|---|---|
| 1 | Quadríceps e posteriores |
| 2 | Peitoral e ombro |
| 3 | Cardio |
| 4 | Dorsal e bíceps |
| 5 | Core e cardio |

Cada exercício tem uma versão para **nível iniciante** e uma para **nível intermediário**.
Os exercícios mudam conforme o local (casa ou academia). Em casa, usamos o próprio corpo,
uma mesa e uma cadeira. Na academia, usamos máquinas e halteres.

Cada dia tem entre 3 e 4 exercícios. Ao lado de cada um aparecem séries e repetições.

## 8. Cálculo nutricional e tabela de alimentação
A partir do peso, da altura, da faixa do IMC, do objetivo e da experiência, o site calcula:
- **Água por dia:** base de 35 ml por kg de peso corporal, acrescida de 150 ml a 300 ml conforme a experiência de treino e de 150 ml a 250 ml conforme o objetivo, exibida em litros e equivalente em copos de 250 ml.
- **Proteínas por dia:** calculadas sobre o peso de referência ajustado pela altura e IMC, aplicando 1,6 a 1,7 g/kg para saúde, 1,8 a 1,9 g/kg para emagrecer e 2,0 a 2,1 g/kg para ganho de massa muscular.
- **Calorias diárias:** estimadas a partir do peso de referência, da altura em centímetros e do fator de atividade da experiência, aplicando redução de 15% para emagrecer, manutenção para saúde e acréscimo de 15% para ganhar massa muscular.
- **Tabela de alimentação sugerida:** exibida logo abaixo da tabela de treinos sugeridos, dividida nas refeições do dia — 4 refeições para Emagrecer e Saúde, e 5 refeições incluindo Ceia para Ganhar massa muscular. Mostra as calorias e proteínas de cada refeição, 2 a 3 opções de refeições brasileiras com porções ajustadas automaticamente às metas da pessoa e o botão expansível "Dica de preparo e substituição".

## 9. Mensagem de resumo
Ao lado das perguntas, o site escreve um resumo curto e natural, incluindo o IMC, o treino e as metas diárias de água, calorias e proteínas.
A frase muda conforme IMC, peso, altura, experiência, objetivo e local. Não há frases sobre aviso de médico no resumo.

## 9. Toque e tela
- Botões e campos com no mínimo 48 px de altura, com espaço entre eles.
- Nada depende de passar o mouse. Tudo abre com um toque.
- Campos numéricos abrem o teclado numérico.
- Tabela de treino que rola para o lado em telas estreitas, sem quebrar o layout.
- Testado em 1366×768, paisagem e retrato.

## 10. Dados e tecnologia
- Um único arquivo `index.html`, com HTML, CSS e JavaScript puros. Sem framework e sem instalação.
- Os dados ficam salvos só no navegador da pessoa (último IMC e respostas).
- Sem login, sem servidor e sem envio de dados para terceiros.

## 11. Fora do escopo
- Conta de usuário e sincronização entre aparelhos.
- Plano de treino individualizado por profissional.
- Registro de peso ao longo do tempo (a aba Peso foi removida).
- Diagnóstico. O site orienta, mas não substitui um médico ou um profissional de educação física.

## 12. Critérios de pronto
- [x] Com 70 kg e 1,75 m, o IMC aparece como 22,9, faixa de peso normal.
- [x] Ao calcular o IMC, as respostas de "Por onde começar" são preenchidas automaticamente.
- [x] Trocar uma resposta atualiza o resumo na hora.
- [x] O botão leva para a aba Exercícios com o treino da semana do objetivo escolhido.
- [x] Cada um dos três objetivos mostra uma divisão diferente.
- [x] Os focos da tabela não têm dois-pontos e usam nomes de grupos musculares.
- [x] Não há aba Peso, botão de tela cheia nem aviso de médico no resumo.
- [x] O rodapé "Desenvolvido por Patricio, 3B" aparece no fim da página.
- [x] Nenhum texto visível usa parênteses.
- [x] Sem erros no console e sem rolagem horizontal.
- [x] Alvos de toque com no mínimo 44 px, testados em 1366×768, 768×1024 e 375×812 com toque emulado.

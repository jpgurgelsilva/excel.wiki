Funções são todas e quaisquer designações atribuídas que expressam resultado.

1. Tudo aquilo que no campo de função que começa com =;
2. Se trabalha com funções a partir de referências relativas, absolutas e mistas;
3. Uma mesma função apresentará diferentes resultados pois é composta de referências relativas;
4. Quando é necessário que algum dos elementos da função seja constante é feito uma referência absoluta (F4);
5. Referências mistas permite combinar referências para rápida replicação da função: enquanto que com dois cifrões se faz uma referência absoluta, o cifrão antes ou depois da letra indica se a referência relativa irá se manter à coluna ou à linha.
6. A auditoria de uma referência é feita rastreando seus precedentes ou dependentes, e, avaliando a estrutura das funções.
7. É possível definir um nome para um dado intervalo facilitando a referência.

Já Fórmulas são designações com operações e estruturas conhecidas.

Fórmulas tem estruturas compostas de argumentos
Argumentos podem ser obrigatórios ou opcionais, geralmente sugeridos em negrito e entre [colchete] respectivamente.

=SOMA(número1;[número2];...)

=PROCV(valor_procurado;matriz_tabela;núm_índice_coluna/linha;[intervalo_pesquisa])

As Fórmulas de Lógica trabalham com uma condições e apresentam resultados para quando verdadeiro ou falso.

=SE(teste_lógico);[valor_verdadeiro];[valor_falso]

=SE(E(logica1;[lógica2]:...);[valor_verdadeiro};[valor_falso])

=SE(OU(logica1;[lógica2];...);[valor_verdadeiro];[valor_falso])

=SE(teste_lógico;[valor_verdadeiro];[valor_falso];SE(teste_lógico;[valor_verdadeiro];[valor_falso];...)))

=CONT.SE(intervalo;"critério")

=SOMASE(intervalo;"critério";[intervalo_soma])

=MÉDIASE(intervalo;"critério";[intervalo_média])

=MÉDIASES(intervalo_média;intervalo_critérios1;"critérios1";[intervalo_critérios2;"critérios2"];...)

As Fórmulas de Pesquisa e Referência permitem buscar e referenciar células e intervalos.

=PROCV(valor_procurado;matriz_tabela;núm_indice_coluna;[procurar_intervalo])

=PROCH(valor_procurado;matriz_tabela;núm_indice_linha;[procurar_intervalo])

( ! ) O argumento matriz_tabela exige que a primeira coluna ou linha seja aquela do valor procurado e que outros motores de busca venham sempre à esquerda. Enquanto [procurar_intervalo] pode ser falso quando procura-se um valor exato e verdadeiro quando procura-se por um valor em um intervalo. Substituir seleções por seleções nomeadas torna a fórmula dinâmica, ou seja, pode-se alterar (inserir/excluir informações) do campo de dados sem alterar os intervalos da fórmula.

Outras fórmulas de Pesquisa e Referência são:

=CORRESP(valor_procurado;matriz_procurada;[tipos_correspondência]

=DESLOC(referência;linhas;colunas;)

=ÍNDICE(matriz;linha;[coluna])

( ! ) O argumento tipos_correspondência pode ser exato, o menor valor mais próximo ou o maior valor mais próximo do procurado. A combinação de uma fórmula que encontra uma referência de um campo de dados e de uma que desloca a referência entre linhas e colunas e encontra seus outros valores é uma PROC sem suas limitações. Devido a uma diferença de contagem é necessário desconta uma unidade na linha para as duas fórmulas encontrarem a mesma referência.

Existem também as Fórmulas de Texto podem ser úteis para extrair informações de planilhas de texto.

=ESQUERDA(texto;[núm_caracteres])

=DIREITA(texto;[núm_caracteres]), para extração de uma quantidade de caracteres de uma célula na dada ordem;

=ARRUMAR(texto), remove espaçamentos do inicio ou fim da célula como caractere indesejado;

=NÚM_CARACT(texto), informa o número de caracteres da cédula;

=PROCURAR("texto_procurado";no_texto;[núm_inicial]), informa o número de caracteres na célula até o encontrar o texto_procurado;

=EXT.TEXTO(texto;núm_inicial;[núm_caracters])

=MAIÚSCULA(texto), converte todos os caracteres para maiúscula;

=MINÚSCULA(texto)

=PRI.MAIÚSCULA(texto), para converter todas as primeiras letras de uma palavra em uma célula;

=CONCACT(texto1;["texto2"];...)

=MUDAR(texto_antigo;núm_inicial;núm_caracteres;[novo_texto])

=SUBSTITUIR(**texto_antigo;novo_texto;[núm_ocorrências]), para concatenar e aplicar modificações à caracteres de diferentes células simultaneamente formando uma nova;

Por fim temos as Fórmulas de Tempo

O Excel tem um algoritmo que conta e converte uma contagem contínua de dias em data (DD/MM/AAAA) sendo 01/01/1900 o dia número 1.
Já as horas são frações do dia, logo se 24h = 1, 12h = 0,5 apesar de haver também formatação para quantificar mais horas do que 24
=DATA(ano;mês:dia)

=TEMPO(hora;minuto;segundo)

=AGORA()

=HOJE()

=DATAM(data_inicial;meses), para saber qual será a data adicionada pelo número de meses;

=FIMMES(data_inicial;meses), para saber o último dia do mês adicionada pelo número de meses;

=DIAS(data_final;data_inicial), para saber quantos dias há entre duas datas;

=DIATRABALHO(data_inicial;dias;[feriados]), para saber quantos dias há entre duas datas descontados pelo número finais de semana e de feriado selecionados;

=DIATRABALHOINTL(**data_inicial;dias;[fimdesemana];[feriados]), para a mesma função anterior porém personalizando o que é fim de semana;

=DIATRABALHOTOTAL(**data_inicial;data_final;[feriados]); para saber o número de dias entre datas descontados o feriados selecionados;

=DIATRABALHOINT(**data_inicial;data_final;[fimdesemana];[feriados])

=DIA.DA.SEMANA(núm_série;[retornar_tipo])
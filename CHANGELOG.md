# Changelog

As mudanças deste repositório ficam registradas aqui. O histórico de antes da separação
(2026-11-26) está no CHANGELOG.md da família.

## [Não lançado]

### Novo
- Paradas com pergunta (Ensino dinâmico, fase ED9, degrau 1): enquanto a replicação de uma rodada, ou da fábrica ao vivo, toca na cena, a animação para sozinha em até três instantes notáveis e um quadro sob a cena pergunta o que está acontecendo, com três respostas. Os instantes são a maior fila da rodada no seu pico, o primeiro bloqueio e a primeira quebra de uma máquina, e saem da própria replicação, sem trabalho de quem escreveu a missão. A máquina da pergunta fica acesa na cena, e depois da resposta o quadro marca a certa. A animação só para quando está tocando: um salto na linha do tempo passa por cima. As respostas não valem nota e não ficam guardadas. Não aparece em prova, no modo aula nem na observação do cronômetro. O professor desliga com `interacao: (paradas: false)` no `pacote.ron`.

### Alterado
- Usa a família pela tag v0.14.0.
- Manual e plano (`docs/`): "Paradas com pergunta" e a seção 5.3.11.

### Corrigido
- O nome visível de um objeto `pulmao` é "Pulmão", com acento.

## [ensino-0.37.0] - 2026-12-01

### Novo
- A amostra do cronômetro vale nota (Ensino dinâmico, fase ED8, degrau 2): missão nova 6.5, "Cronometre você". Não há tempos prontos: o aluno cronometra pelo menos dez ciclos do posto de aperto na cena e, com a própria amostra, responde a quatro perguntas (a média, o tempo normal, o tempo padrão e os ciclos a cronometrar). O tempo médio do posto muda de aluno para aluno. As respostas são conferidas com a amostra do aluno, e a amostra é conferida com o posto: ela é aceita com dez leituras ou mais e a média a até 5 % do tempo verdadeiro. Antes de simular, a tela mostra só a tabela dos tempos. Depois, as contas e o tempo verdadeiro de cada ciclo. As respostas travam na primeira rodada e se abrem de novo com uma amostra diferente. A amostra vai assinada na tentativa, e a correção do professor chega à mesma nota. "Copiar os tempos" serve a uma planilha, e "Analisar no UTSim Estatística" abre o app com a amostra, quando instalado. A missão 6.5 fica fora do sorteio de prova e do modo aula.

### Alterado
- Usa a família pela tag v0.13.0.
- Manual e plano (`docs/`): "A amostra que vale nota (missão 6.5)" e a seção 5.3.10.
- A campanha embutida ganhou a missão 6.5: o hash do pacote é outro. A nota das outras missões é a mesma.

## [ensino-0.36.0] - 2026-12-01

### Novo
- Cronômetro na cena (Ensino dinâmico, fase ED8, degrau 1): na missão 6.4, o aluno cronometra o posto de aperto enquanto ele roda na cena. "Marcar o início" e "Marcar o fim", sob a cena, ou a barra de espaço, registram cada ciclo, e as leituras enchem uma tabela. Embaixo dela ficam a média, o desvio padrão e o número de ciclos a cronometrar para um erro de 5 % com 95 % de confiança, calculado com a própria amostra. "Conferir com o modelo" mostra o tempo verdadeiro de cada ciclo ao lado da leitura e separa o erro de leitura do erro de amostragem. A observação é meia hora do posto: em 1× ela roda no tempo real, e quanto mais rápida, maior o erro de cada leitura. O cronômetro é prática: a amostra não vale nota e não vai para o diário. Não aparece em prova nem no modo aula.

### Alterado
- Usa a família pela tag v0.12.0.
- Manual e plano (`docs/`): "Cronômetro na cena" e a seção 5.3.9.
- A campanha embutida mudou (a missão 6.4 ganhou o campo `cronometro` e um parágrafo): o hash do pacote é outro. A nota das missões é a mesma.

## [ensino-0.35.0] - 2026-12-01

### Novo
- Votos pelo app dos alunos no modo aula (Ensino dinâmico, fase ED7, degrau 2): no modo aula, o professor liga "Votos pelo app" e escolhe a pasta da turma. O app de cada aluno que entrou na turma pela pasta mostra a faixa "Aula ao vivo" e as perguntas da missão. Um clique numa opção envia o voto, e dá para mudar enquanto a votação está aberta. Na tela do professor as barras se enchem sozinhas, com quantos votos chegaram e quantos faltam. "Votar de novo" abre a segunda votação nos apps. A votação fecha quando o professor sai do passo da previsão, e no confronto cada aluno vê a resposta certa ao lado do próprio voto. Para um número, cada aluno envia um palpite. Não há servidor: os votos viajam por arquivos na pasta da turma (`aula/sessao.json` e `aula/votos/<registro>.json`), e o app do professor relê a pasta a cada dois segundos. Numa pasta sincronizada pela internet, um voto pode levar até um minuto. Nada vai para o progresso, o diário ou as entregas. A faixa não aparece em prova.

### Alterado
- Usa a família pela tag v0.11.0.
- Manual e plano (`docs/`): "Votos pelo app dos alunos", "Aula ao vivo" e a seção 5.3.8.

### Corrigido
- A etiqueta de uma previsão marcada na cena ("sua previsão", "previsão da turma") saía cortada quando a estação ficava no pé do desenho. Agora ela procura um lugar dentro da cena.

## [ensino-0.34.0] - 2026-12-01

### Novo
- Modo aula no projetor (Ensino dinâmico, fase ED7, degrau 1): com o modo professor ligado, "Abrir no modo aula", no mapa ou no alto de uma missão, abre a missão na janela inteira, sem a barra lateral e com a letra maior, em cinco passos: situação, previsão, decisão, rodada e confronto. Na previsão o professor digita as mãos levantadas de cada opção, e "Votar de novo" abre a segunda votação, para depois da conversa em duplas. A opção mais votada vale como a previsão da turma e aparece na cena. Para um número, o professor digita alguns palpites. A rodada roda sozinha quando o passo chega. No confronto, os votos ficam ao lado da resposta certa, com o acerto de cada votação e o que a conversa mudou, seguidos do resultado contra a meta e das perguntas para discutir. Page Down e Page Up, as teclas do passador de slides, trocam de passo. Nada vai para o progresso nem para o diário do professor. "Guardar os votos" acrescenta os votos a `aulas/votos.csv` na pasta do perfil. Não existe em prova nem em missão de modelagem. Os alunos ainda não votam pelo próprio app.

### Alterado
- Usa a família pela tag v0.10.0.
- Manual e plano (`docs/`): "Modo aula (projetor)" e a seção 5.3.7.
- Os títulos das partes da missão, os do enunciado e a régua da previsão acompanham o tamanho da letra escolhido em Ajustes.

## [ensino-0.33.0] - 2026-11-30

### Novo
- Medalhas e domínio dos conceitos (Ensino dinâmico, fase ED6): cada missão oferece até quatro medalhas ("De primeira", "Enxuta", "Sem dicas" e "Cientista"), que aparecem sob o resultado, com o convite para a próxima que ainda dá para ganhar, e como pontos no cartão da missão no mapa. "Domínio dos conceitos", no mapa e no glossário, mostra por conceito quantas das missões dele estão resolvidas com duas estrelas ou mais. Tudo sai do progresso do aluno: não vale nota, não vai para o professor e não aparece em prova. Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.8.0.
- Manual e plano (`docs/`): "Medalhas", "Domínio dos conceitos" e a seção 5.3.6.

## [ensino-0.32.0] - 2026-11-30

### Novo
- Dicas que apontam (Ensino dinâmico, fase ED5): a dica de nível 2 acende na cena um anel pulsante nos objetos que as alavancas mexem, com "olhe a ocupação" ou "olhe a fila". Em "O que aconteceu", cada frase sobre um objeto do desenho ganha "ver na cena": o objeto acende e a animação vai ao instante em que a fila que o alimenta é a maior. A lista da missão, no alto, marca a previsão, o orçamento, a meta e a justificativa. Numa missão de modelagem, a estrutura do modelo é conferida ao ler o arquivo, antes de qualquer rodada. Nada disso aparece em prova. Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.7.0.
- Manual e plano (`docs/`): "A lista da missão", "Dicas que apontam" e a seção 5.3.5.

## [ensino-0.31.0] - 2026-11-30

### Novo
- Prever, observar, explicar (Ensino dinâmico, fase ED4): a previsão sobre um objeto do desenho é respondida com um clique na máquina, e a cena mostra a resposta ao lado da previsão. O aluno diz quão seguro está das previsões. A partir da segunda rodada, com outras decisões, a tela pede uma aposta sobre a medida principal (melhorar, ficar igual ou piorar), e o resultado diz se ela estava certa. "Suas rodadas" mostra um ponto por rodada de nota, e um clique traz de volta as decisões daquela rodada. Uma previsão de número ganha uma régua com a resposta, o valor certo e a faixa aceita. O professor vê as apostas certas e a certeza da previsão na dica da célula da matriz. Confiança e aposta não valem ponto. Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.6.0.
- Manual e plano (`docs/`): "Prever em toda rodada" e a seção 5.3.4.

## [ensino-0.30.0] - 2026-11-30

### Novo
- Mãos na fábrica (Ensino dinâmico, fase ED3): o cartão de cada alavanca na cena tem os botões de menos e de mais, e o custo das decisões contra o orçamento fica numa barra no alto da missão. "A fábrica ao vivo": depois de confirmar a previsão, cada mudança numa decisão roda uma replicação inteira em segundo plano e a mostra na cena e no gráfico, marcada como amostra. "Outra replicação" roda a seguinte, e cada uma vira um ponto numa faixa ao lado da meta. São as mesmas replicações da rodada que dá a nota: depois de simular, a faixa mostra a média com o intervalo. A previsão confirmada fica no progresso e volta travada. A amostra não aparece em prova, em missão que conta as rodadas, de modelagem ou só de dados, e não muda a nota. Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.5.0.
- Manual e plano (`docs/`): "Decidir na cena", "A fábrica ao vivo" e a seção 5.3.3.

## [ensino-0.29.0] - 2026-11-30

### Novo
- A fila no tempo (Ensino dinâmico, fase ED2): sob o resultado da missão, um gráfico mostra a replicação ao longo do tempo, com as peças em espera em cada fila e as que estão no sistema. Ele acompanha a animação, e um clique ou arrasto leva a animação e a cena a outro instante. "Comparar com o estado inicial" põe o estado inicial ao lado da tentativa, na mesma escala. A tabela sob o gráfico dá a média no tempo e o máximo de cada série, antes e depois. Uma linha fina sob a cena mostra o ponto da replicação e também se arrasta. Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.4.0 (que traz também a 0.3.1, do `utsim-scene`).
- Manual e plano (`docs/`): "A fila no tempo" e a seção 5.3.2.

### Corrigido
- Na animação da rodada, a peça que está numa ligação com tempo sai do objeto de origem na partida, como o relatório da replicação conta.

## [ensino-0.28.0] - 2026-11-30

### Novo
- Cena viva (Ensino dinâmico, fase ED1): depois de uma rodada, a replicação toca sobre o desenho do enunciado, que fica fixo no alto da missão enquanto o resto rola. As peças se empilham nas filas, com a contagem, e andam de um objeto para o outro. Cada máquina ganha uma luz no piso e uma etiqueta com o estado escrito e a parte do tempo em que esteve ocupada até aquele instante. Cada saída conta o que saiu. Um cartão pisca quando o conteúdo muda, e a medida corre até o valor novo. Se o aluno muda uma decisão depois da rodada, a animação sai da cena e um aviso pede nova rodada. "Soltar a cena" faz a cena rolar com a página. As missões sem cena seguem com o esquema de caixas, que nas outras fica em "Esquema da linha". Textos nas cinco línguas.

### Alterado
- Usa a família pela tag v0.3.0.
- Os enunciados das missões 1.4, 5.1 e 5.2 falam da animação, não mais da "vista 2D".
- Manual e plano (`docs/`): a seção "A fábrica em movimento" e a 5.3.1 "Cena viva".

## [ensino-0.27.1] - 2026-11-30

### Alterado
- Usa a família pela tag v0.2.3. Com ela, a barra lateral ganha um pé (a língua não sai mais cortada, v0.2.2) e o editor de missões guarda a chave "Salvamento automático" de cada pacote no perfil (v0.2.3); antes, a escolha valia só enquanto o app estava aberto.
- README: a tag da família não é mais citada no texto (ela fica no `Cargo.toml`).

## [ensino-0.27.0] - 2026-11-27

### Novo
- UTSim Ensino: pacote de missões "Fábrica verde" (UTSim Ambiental, AM12), com quatro casos de uma linha de pintura: a energia gasta sem produzir, a mochila de impacto do refugo, o destino dos resíduos e o compromisso entre custo e carbono. As missões leem as métricas ambientais de cada nó, que a família 0.2.1 publica no relatório. Os fatores são didáticos.

### Alterado
- Usa a família pela tag v0.2.1.

### Corrigido
- `scripts/publicar-ensino.sh`: os pacotes de missões e os elementos 3D vêm da família (o checkout da tag do Cargo.toml, ou `UTSIM_FAMILIA`). Antes, o script procurava `ensino/pacotes` e `assets/modelos3d` neste repositório, que não os tem desde a separação.

### Alterado
- Repositório próprio, separado do monorepo da família UTSim; usa a família pela tag v0.1.0.

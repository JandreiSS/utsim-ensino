# Changelog

As mudanças deste repositório ficam registradas aqui. O histórico de antes da separação
(2026-11-26) está no CHANGELOG.md da família.

## [Não lançado]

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

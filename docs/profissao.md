# Profissão do aldeão

**Situação:** adotada.

## Problema

No jogo, a profissão de um aldeão se sustenta de duas formas, uma depois da outra:

- **antes da primeira troca**, pela reivindicação de um bloco de trabalho. Se o bloco é destruído, o aldeão volta a ficar desempregado;
- **depois da primeira troca**, pela própria troca. A profissão fica fixada e o aldeão não a perde mais, nem sem bloco. É por isso que salões de troca às vezes removem os blocos depois de fixar as profissões.

Só um aldeão empregado negocia, então ter a profissão fixada pressupõe estar empregado.

## Alternativas descartadas

- **`role Comerciante` fundado em `relator Troca`, com as profissões abaixo dele.** Exigia que todo açougueiro já tivesse negociado, mas o aldeão vira açougueiro ao reivindicar o defumador, antes de qualquer troca. A troca também não é um relator: é instantânea, e várias trocas entre o mesmo jogador e o mesmo aldeão ficavam indistinguíveis (`RepRel`).
- **`AldeaoEmpregado` fundado diretamente em `Reivindicacao`.** Um aldeão com a profissão fixada que perdesse o bloco deixaria de ser empregado, o que contradiz o jogo.
- **Participação na `Troca` a partir de `AldeaoEmpregado`.** Diz que o aldeão estava empregado na hora da troca, mas não que continua empregado depois. Gera o aviso `historical-event-source-can-lapse`.
- **`AldeaoComProfissaoFixada` especializando `AldeaoEmpregado`, num `complete genset` com `AldeaoEmpregadoComBloco`.** Como um papel histórico não termina, o `Emprego` do aldeão que negociou também não poderia terminar. A regra do jogo ficava na estrutura, mas como efeito da taxonomia, sem estar escrita no `Emprego`, e o Tonto emitia `historical-role-specializes-anti-rigid`. O genset também declarava a especialização, então não podia ficar.
- **`relator Emprego` ligando `AldeaoEmpregado` à `Profissao`, com as profissões como papéis no modelo (`role Açougueiro (instanceOf Profissao) specializes AldeaoEmpregado`).** O `Emprego` ligava o aldeão a um tipo, e não a outro indivíduo, então não era um relator de verdade: o que ele dizia é que o aldeão é instância de uma profissão. Também deixava fora da estrutura as duas formas de o aldeão ser empregado. Trocado por sugestão do professor.
- **`AldeaoEmpregado` como `roleMixin`.** Seria a leitura mais literal, porque todo aldeão já foi desempregado um dia. Mas um `historicalRole` abaixo de um tipo anti-rígido volta a gerar `historical-role-specializes-anti-rigid`.

## Solução adotada

Em `src/hmmm.tonto`, por sugestão do professor:

- `type Profissao` é um tipo de ordem superior cujas instâncias são as profissões. As profissões (açougueiro, clérigo, ...) ficam nos dados, como os tipos de oferta, e não no modelo.
- `mixin AldeaoEmpregado` tem uma `@instantiation` para `Profissao`, sem `const`: um aldeão que ainda não negociou pode perder o bloco e depois reivindicar o de outra profissão. No gUFO, isso sai como `hmmm:Profissao gufo:partitions hmmm:AldeaoEmpregado`.
- `role AldeaoEmpregadoComBloco` e `historicalRole AldeaoComProfissaoFixada` especializam `Aldeao` e `AldeaoEmpregado`, num `complete genset formasDeEmprego`. O genset não é `disjoint`, porque um aldeão pode reivindicar um bloco e já ter negociado.
- `relator Reivindicacao` liga o `AldeaoEmpregadoComBloco` ao `BlocoDeTrabalho`, e funda esse papel.
- `event Troca`, com participações a partir dos tipos rígidos `Aldeao` e `Jogador` (`negociouEm`).
- `AldeaoComProfissaoFixada` é derivado de `Aldeao.negociouEm`, no padrão `historical-role`: a participação vem do tipo rígido, e não do papel que pode acabar.

O `mixin`, por ser semi-rígido, é o que permite o papel histórico ficar abaixo de `AldeaoEmpregado` sem o aviso `historical-role-specializes-anti-rigid`.

Com isso, a estrutura diz:

- um aldeão é empregado se, e somente se, reivindica um bloco ou já negociou;
- um aldeão empregado que reivindica um bloco tem uma `Reivindicacao`;
- um aldeão que negociou uma vez passa a ser `AldeaoComProfissaoFixada` e não deixa mais de ser e, portanto, não deixa mais de ser empregado;
- todo aldeão empregado é instância de exatamente uma profissão.

Nos dados, uma profissão é uma classe que é instância de `hmmm:Profissao`, e o aldeão é instância dela:

```turtle
profissao:butcher a hmmm:Profissao, owl:Class ;
    rdfs:subClassOf hmmm:AldeaoEmpregado .

mundo:aldeao-1 a profissao:butcher, hmmm:AldeaoEmpregadoComBloco .
```

## Restrições fora da estrutura

- Só um aldeão empregado negocia: na hora de uma `Troca`, o aldeão que participa dela é `AldeaoEmpregado`.
- A profissão de um `AldeaoComProfissaoFixada` não muda mais.
- O bloco reivindicado deve ser o da profissão. A A-box de exemplo traz os 13 pares de tipos de bloco e profissões da Java Edition; a estrutura ainda não garante que a `Reivindicacao` de um bloco concreto seja compatível com a profissão do aldeão.

## Em aberto

- Se a reivindicação deve ser um evento que cria o vínculo do aldeão com a profissão (`@creation`).
- Confirmar com o professor que `mixin`, e não `roleMixin`, é a leitura pretendida para `AldeaoEmpregado`.
- Renomear `AldeaoComProfissaoFixada` para algo como `AldeaoQueJaNegociou`, que é o critério do papel.

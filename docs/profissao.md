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

## Solução adotada

Em `src/hmmm.tonto`:

- `type Profissao` é um tipo de ordem superior cujas instâncias são as profissões (`Açougueiro`, `Clérigo`, ...), no padrão `categorization-odell`. O genset `profissão` o declara como `categorizer`.
- `relator Emprego` liga o `AldeaoEmpregado` à sua `Profissao` e funda o papel `AldeaoEmpregado`. A documentação dele diz quando começa e quando pode terminar.
- `relator Reivindicacao` liga o `AldeaoEmpregadoComBloco` ao `BlocoDeTrabalho`.
- `event Troca`, com participações a partir dos tipos rígidos `Aldeao` e `Jogador` (`negociouEm`).
- `historicalRole AldeaoComProfissaoFixada specializes Aldeao derivedFrom Aldeao.negociouEm`, no padrão `historical-role`: o papel histórico especializa o tipo rígido, e não o papel que pode acabar.

Com isso, a estrutura diz:

- um aldeão é empregado enquanto existir o `Emprego` dele;
- um aldeão empregado que reivindica um bloco tem uma `Reivindicacao`;
- um aldeão que negociou uma vez passa a ser `AldeaoComProfissaoFixada` e não deixa mais de ser.

## Restrições fora da estrutura

- Todo aldeão empregado reivindica um bloco, ou já negociou, ou os dois.
- Só um aldeão empregado negocia: na hora de uma `Troca`, o aldeão que participa dela é `AldeaoEmpregado`.
- Depois da primeira troca, o `Emprego` do aldeão não termina mais, nem se o bloco de trabalho for destruído. Portanto todo `AldeaoComProfissaoFixada` é `AldeaoEmpregado`.
- A `Profissao` ligada ao `Emprego` deve ser a mesma role do aldeão: se o emprego aponta para Açougueiro, o aldeão é `Açougueiro`.
- O bloco reivindicado deve ser o da profissão (defumador para açougueiro, suporte de poções para clérigo). Expressar isso exige tipos de bloco ligados a `Profissao`, ainda não modelados.

## Em aberto

- Se a reivindicação deve ser um evento que cria o `Emprego` (`@creation`).
- Tornar o genset `profissão` `complete` quando as 13 profissões estiverem no modelo.
- Trocar o `relator Emprego` por um `@instantiation` de `AldeaoEmpregado` para `Profissao`. O `Emprego` liga o aldeão a um tipo, e não a outro indivíduo. Sem ele, `AldeaoEmpregado`, `Açougueiro` e `Clérigo` ficam sem relator que os funde (`role-without-relator`), porque o emprego se sustenta pela reivindicação ou pela troca já feita.
- Renomear `AldeaoComProfissaoFixada` para algo como `AldeaoQueJaNegociou`, que é o critério do papel.

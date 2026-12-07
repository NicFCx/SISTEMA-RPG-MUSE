# Sistema de RPG Mouse — Documento-Mestre

**Última atualização:** 05/12/2026 (com base nos exports recebidos nesta data)
**Autor das mensagens:** nico. (nos exports do WhatsApp)
**Status:** em desenvolvimento. Magias em desenvolvimento; classes com apenas 1 trilha detalhada (Guerreiro).

## Fontes

Exports do WhatsApp (7 arquivos, 2.431 linhas no total), em `workspace/rpg-mouse/all/`:

| Arquivo | Conteúdo principal |
|---|---|
| Conversa do WhatsApp com Sistemas Principais.txt | Guia geral e Conceitos (Save, Run, Short Save) |
| Conversa do WhatsApp com Raças.txt | Modelo de raça, 18 raças detalhadas, resumo das raças, Híbridos |
| Conversa do WhatsApp com Classes.txt | 30 classes, pré-arquétipos por classe, modelo de trilha, Guerreiro detalhado |
| Conversa do WhatsApp com Magias.txt | Sistema de Magia, Espaços de Magia, 71 magias/truques catalogados |
| Conversa do WhatsApp com Combate e Interações.txt | Atributos, Habilidades, Sistema de Magia (repetido), Perigos da Natureza, Armas, Sistema de Combate, Sub-atributos |
| Conversa do WhatsApp com Social e Roleplay.txt | Categorias de Tamanho, Perícias e Pontos de Perícia |
| Conversa do WhatsApp com Lore, Ficha e Criação..txt | Progressão (níveis 1–20) e Antecedentes (sistema ODA) |

**Convenção deste documento:** a redação original foi preservada sempre que possível. Nada foi inventado. O que está incompleto, vazio ou contraditório está marcado como **Pendente / a confirmar**. Os comandos citados nos grupos (`/Nome da Classe`, `/Raça`, `/Nome da magia`) são formas de pesquisa dentro dos grupos do WhatsApp.

---

## 1. Guia geral (Sistemas Principais, 29/11/2026)

- **Raças**: Biologia e Consciência Social.
- **Classes**: Arquétipos gerais (Combate / Sociais / Econômicos)
- **Antecedentes**: Sistema ODA (Origem / Destino / Antepassado)
- **Bençãos e Maldições**: Casualidade e Desenvolvimento.
- **Talentos**: Proficiências e Desenvolvimento mecânico.
- **Atributos**: Base de dados

> **Pendente / a confirmar:** o sistema de **Bençãos e Maldições** é citado no Guia e nos Antecedentes (Amaldiçoado recebe 1 Maldição; Abençoado recebe 1 Benção), mas não há nenhuma lista ou regra detalhada dele nos arquivos. **Resolvido em 05/12/2026 pelo usuário: Talentos = Perícias** (as 22 Perícias de Social e Roleplay, seção 11) — não confundir com Habilidades (seção 6), que têm lista própria.

## 2. Conceitos (Sistemas Principais, 29/11/2026)

Nomes para certas ações ou eventos no RPG, em RolePlay ou "Off".

### Save
Atualização de Ficha. Alguns efeitos de magias ou itens duram até a ficha ser atualizada, no sistema essa atualização e qualquer outra atualização de ficha se chama "Save". Não é possível usar nada que não esteja em uma ficha de personagem enviada em um Save. Caso não queira fazer um "Save" no momento, deve arquivar no momento em que ganhar, todo ganho e recompensa no privado de algum ADM, e enviar o print no momento da atualização, quando for o fazer.

### Run
Descreve toda a duração de um evento narrativo, seja um combate, uma interação casual, ou uma narração de missão, evento ou saga. Simplesmente da primeira cena até a última. Em eventos desse tipo pausados, que permitem a atualização de fichas, a Run se inicia outra na "Parte 2".

### Short Save
Um evento ingame, dentro de uma "Run". Se trata de um período de descanso, aonde o HP é recuperado em 100%, mas os efeitos e condições não reiniciam, não configurando um "Save" padrão. Como um período de viagem resumido em uma narração, a passagem de dias em uma vila, ou simplesmente passar a noite durante a exploração de uma Masmorra. Para efeitos de métrica ou escala, cada Short save pula 5 turnos.

---

## 3. Atributos (Combate e Interações, 29/11/2026)

### Atributos Físicos
- **Força (FOR)**: Capacidade de carga, poder de arremesso e salto. Ataques com arma corpo a corpo.
- **Constituição (CON)**: Quantidade de Vida, saúde e vigor e Resistência a efeitos negativos.
- **Destreza (DES)**: Ataques desarmados e a velocidade de deslocamento, capacidade de esquiva e iniciativa.

### Atributos Mentais / Conjuração
- **Carisma (CAR)**: Potencial de Persuasão e Intimidação. Força de personalidade.
- **Sabedoria (SAB)**: Mede sua inteligência prática, conexão com o mundo. Aumenta sua percepção sensorial e intuição. Além da força de vontade.
- **Inteligência (INT)**: Mede seu raciocínio lógico, conhecimento acadêmico e memória.

### Testes de Atributos
- **Modificadores**: Em testes cujo seus atributos fazem diferença, os respectivos aumentos são calculados da seguinte forma: Atributo - 10 ÷ 2 = Bônus ou Redução. O resultado é arredondado pra baixo. **Exceção: se o resultado de Atributo - 10 for negativo, ele não é dividido por 2.**
  - **Resolvido em 05/12/2026 pelo usuário:** a parte que dizia "se multiplica por 2 se for negativo" foi removida. Regra final: resultado negativo não divide. Ex.: atributo 14 → (14-10) ÷ 2 = +2; atributo 12 → +1; atributo 10 → 0; atributo 9 → -1; atributo 8 → -2.
- **Limites**: Inicialmente não é possível ter mais de 17 em um atributo. O máximo de um atributo naturalmente é 30. É impossível ter menos de 8 em um atributo naturalmente. Abaixo disso é considerado sub humano.
  - Exceção escrita no original: a característica racial **Fragilidade** dos Humanos permite reduzir atributos abaixo de 8, habilitando redistribuição na criação da ficha (ver seção 13).
- **Criação**: Na criação de ficha você pode distribuir 25 pontos, respeitando o limite máximo de 17 inciais. Todos os atributos são naturalmente fixados em 8. (Não desconte dos seus pontos).

---

## 4. Sub-atributos (Combate e Interações, 05/12/2026)

- **Pontos de Vida (HP)**: Representa a vida máxima de seu personagem. Ao chegar a 0 você fica incapacitado, mas não morto.
  - *Nível de personagem ÷ 2 × Constituição*
  - **Resolvido em 05/12/2026 pelo usuário:** é o atributo puro de Constituição. Fórmula: (Nível ÷ 2) × Constituição (valor puro). Ex. do usuário: nível 20, CON 30 = 10 × 30 = 300 HP.
- **Pontos de Magia (PM)**: Representa a quantidade de vezes que pode usar magia em combate em diferentes níveis. O atributo mede a quantidade.
  - *Modificador de conjuração + Nivel de classe mágica = Quantidade*
  - **Resolvido em 05/12/2026 pelo usuário:** "nível de classe mágica" = nível da trilha da classe, não o nível do personagem. Ex.: personagem nível 10 com 5 níveis de Mago e 5 de Guerreiro soma só os 5 de Mago + modificador de conjuração. Modificador de conjuração = CAR, SAB ou INT, dependendo da classe.
- **Pontos de Defesa (PD)**: Representa a dificuldade para lhe acertar, seja por ter evitado o golpe com uma esquiva, ou um bloqueio.
  - *Sem Armadura*: Modificador de Destreza + 10 = P.D
  - **Resolvido em 05/12/2026 pelo usuário:** P.A = Ponto de Armadura, P.D = Ponto de Defesa, é tudo a mesma coisa — erro de digitação, o certo é tudo **P.D**. Ocorrências de P.A encontradas nos arquivos (corrigidas para P.D no documento-mestre em 05/12/2026; o usuário confirmou em 05/12/2026 que também já corrigiu nos grupos do WhatsApp): 1) Classes — Guerreiro Duelista, Nvl 9, Manobra Ágil; 2) Combate — habilidade Combate Defensivo; 3) Combate — Sub-atributos, Sem Armadura: DES + 10 = PA; 4) Magias — Clima frio (Gelo 2); 5) Magias — Devolução gélida (Gelo 1); 6) Magias — Derreter Armadura (Ácido 1); 7) Magias — Armadura ácida (Ácido 5).
- **Iniciativa (INC)**: Sua vantagem na ordem de ações. Define também quantas ações pode fazer por turno.
  - *Ordem de Ação*: Modificador de Destreza + D20.
  - *Ações por turno*: 2 × Modificador de Destreza. (Min: 1)
- **Deslocamento (DSL)**: Sua velocidade de movimento, quanto você pode se deslocar em um combate, e quão rápido você é.
  - *Deslocamento*: Modificador de Destreza × 5 = Metros de deslocamento por turno. (Min: 2m)
  - *Velocidade*: Trabalha com a folga do deslocamento. (Ex: Se você possui 10m de deslocamento por turno, e se move 5m, fica 5 de folga, esses 5 se somam nos 10 para o próximo turno) A folga nunca pode ser maior que seu deslocamento total. (Ex: Mesmo que todo turno você gaste 5 e acumule uma folga de 5, sua folga nunca passará de 10, travando o deslocamento máximo em 2× o seu base).
  - *Salto*: Pode saltar a distância do seu deslocamento atual, mas gasta apenas metade da distância. Cada salto é 1 ação. (Min: 1m de salto)
  - *Nado*: Pode nadar a metade da distância do seu deslocamento atual, mas gasta todo deslocamento.
- **Capacidade de Carga (CC)**: Define quanto peso em equipamentos e itens seu personagem consegue carregar, em resumo, seus Slots úteis de inventario.
  - *Carga*: Modificador de Força × 2 = Slots de Inventário. (Min: 2)
  - *Erguer*: Força × Constituição = Quilos de Peso.
  - *Empurrar*: Força × Força = Quilos de Peso.
  - *Sobrecarga*: Você pode carregar quantos itens quiser no inventário, mas a cada item acumulado além dos seus Slots de "Carga" seu deslocamento diminui em 50%.
- **Alcance (ALC)**: Define seu alcance para ataques mágicos, disparos com armas, arremessos e pulos verticais.
  - *Alcance Mágico*: Modificador de Conjuração × 5m.
  - *Disparo*: Modificador de Destreza × 5m.
  - *Arremesso*: Modificador de Força × 5m.
  - *Pulo*: Modificador de força + Deslocamento (Gasta o deslocamento usado) = Valor em altura.

---

## 5. Perícias (Social e Roleplay, 30/11/2026)

"Habilidades" Inatas de seu personagem que regem a aptidão dele com certas situações, sejam em combate ou não. Cada Perícia trabalha junto com um atributo em específico, usando o modificador do mesmo para definir seu resultado.

- **Força**: Potencia Física (Quebrar Objetos, erguer ou mover pesos); Atletismo (escalar, nadar e saltar grandes distâncias).
- **Constituição**: Energia (Resistir à pressão, aguentar longas seções de esforço físico, resistir a cansaço ou fadiga); Fôlego (Capacidade de aguentar sufocamento e Segurar o ar sem apagar).
- **Destreza**: Prestidigitação (Agilidade manual, delicadeza de movimento e precisão); Furtividade (Esconder-se, se esgueirar por esconderijos sem ser descoberto); Acrobacias (Manter equilíbrio em uma situação ou terreno difícil. Como se mover por um chão escorregadio, ou passar por uma ponte balançando).
- **Inteligência**: Medicina (Diagnosticar uma doença, reconhecer ferimentos ou problemas biológicos e estabilizar a saúde de um parceiro); Arcanismo (Conhecimento sobre magias e itens mágicos); Natureza (Conhecimento sobre os ciclos naturais. Fauna e Flora); História (Conhecimento sobre o passado, acontecimentos e detalhes para ligar eventos); Religião (Conhecimento sobre culturas, deuses e crenças).
- **Sabedoria**: Intuição (Instinto de sobrevivência, capacidade de prever ou sentir ameaças antecipadamente); Sobrevivência (Definir rotas, rastrear alvos, prever o tempo, e identificar perigos naturais); Investigação (Capacidade investigativa, discernir disfarces ou descobrir mistérios); Adestrar Animais (Conhecimento comportamental. Acalmar e comandar criaturas); Percepção (Representa o quanto o personagem está atento ao ambiente sem fazer uma ação específica de busca. Usada para notar o que acontece ao redor por meio dos sentidos — ouvir sons, enxergar detalhes, perceber movimentos ou identificar presenças ocultas).
- **Carisma**: Apresentação (Entretenimento e capacidade de distração); Intimidação (Impor medo ou ameaça para convencer alguém. Usando brutalidade ou hostilidade); Persuasão (Convencer com boa índole alguém, influenciar ou promover boa fé a alguém); Manipulação (Capacidade de esconder a verdade com palavras ou atos. Abrange desde contar mentiras simples, até manter um disfarce).
- **Neutro**: Perícia Marcial (Não usa nenhum atributo ou requer qualquer teste/situação. Periciais marciais ditam quais armas e armaduras o detentor tem afinidade, por possuir afinidade pode usar com perfeição tudo que há direito. Se não houver afinidade (perícia) com aquela categoria de arma, reduz o dado do dano pela metade, e não pode usar as habilidades, efeitos, ou ações específicas daquela arma).

### Pontos de Perícia (PP)
Ao usuário realizar algumas dessas ações de forma decisiva em uma Narração, o narrador pode optar por ordenar um teste de tal perícia. Esse teste é feito usando um D20 com dificuldade estabelecida pelo próprio narrador.

Normalmente o teste em base utiliza do resultado do D20 + o modificador do atributo regente para determinar se a ação foi concretizada com sucesso. Em alguns casos o próprio bônus padrão já supera a dificuldade, sendo possível perder no teste apenas em casos de tirar uma *Falha Crítica* (Resultado 1 no dado).

Mas essa é apenas a base. Enquanto evolui o personagem pode adquirir mais aptidão em áreas específicas, ganhando pontos de perícia (PP) para alocar em qualquer uma das perícias acima.

O personagem ganha 1 PP (ponto de perícia) a cada 4 níveis de personagem, podendo chegar até no máximo 5 pontos bônus. Esses pontos acrescentam no resultado dos testes junto a seus modificadores de atributo, garantindo um resultado quase garantido.

É impossível alocar mais de 5pp em uma única perícia, bônus externos e vantagens ainda são contabilizadas. Como o modificador de atributo.

---

## 6. Habilidades (Combate e Interações, 29/11/2026)

Aprimoramento de personagem, skill de efeito passivo ou pseudo ativo, até mesmo bônus fixos.

- **Aprimorar Atributo**: Recebe +2 pontos de Atributo. (×)
- **Sobrevida**: Aumenta em +3 sua vida por nível de personagem. (ø)
- **Mestre Elemental**: Se especializa em um elemento específico, escolhendo entre Gelo, Fogo, Água, Terra, Vento, Veneno, Ácido ou Relâmpago. Passa a Ignorar resistências a esse elemento. Todo resultado 1 referente a ataque ou uso desse elemento é arredondado para 2. (×)
- **Mestre Marcial**: Consegue Maestria de batalha com armas que já possua proficiência. Em caso de uso de armas marciais, ou corpo a corpo, ganha proficiência em 2 estilos de combate. Pode gastar até 2 pontos de Superioridade Marcial ao atacar com a arma/estilo específico. Cada ponto é um dado de Superioridade. +1d6 para adicionar a rolagem de acerto e dano do ataque. (ø)
- **Agarrador**: Você desenvolveu a habilidade de manter pessoas presas. Recebe *Vantagem* em ataques contra oponentes que esteja agarrando. Pode usar *Agarre Marcial* em oponentes que segurar. Caso tenha sucesso a criatura não poderá se soltar até o fim do combate, ou até que você a solte. (ø)
- **Atento**: Recebe +5 de Inciativa. Não pode ser surpreendido. (ø)
- **Ambidestria**: Pode usar duas armas mesmo sem a categoria de "1 Mão" desde que sejam leves. Ao atacar usando as duas armas ao mesmo tempo pode optar por adicionar o dano das duas ao ataque, OU rolar o acerto 2 vezes. (ø)
- **Ataque Melhorado**: Pode rolar seu ataque corpo a corpo duas vezes e escolher o melhor resultado. (ø)
- **Briga de Taberna**: Especialista em briga de bar e guerra de rua. Adiciona seu modificador de força ao dano de ataques desarmados, arremesso, e armas improvisadas, 2 vezes. +1 Força *ou* Constituição. (ø)
- **Atleta**: Proficiência em movimento extenso e esforço físico. Ganha *vantagem* em testes de Atletismo. +1 Força *ou* Destreza. (ø)
- **Atirador de Elite**: Perde a desvantagem para disparo em terreno difícil. Ganha um poder de foco surpreendente, adicionando +1d4 a sua chance de acerto de disparos, mas perde 1d4 na de dano. (Pode ser ativada ou desativada) (×)
- **Fuzileiro**: Ganha a capacidade de dar +1 disparo por ação de ataque. Ganha +1d6 de dano com armas a distância, mas perde 1d4 na chance de acerto. (×)
- **Conjurador de Guerra**: Tem *vantagem* na rolagem de dano das suas magias. Ganha +1 em dano na magia conjurada, por nível da magia. (ø)
- **Combate Montado**: Ganha *vantagem* em rolagens de ataque contra oponentes menores que sua montaria. Enquanto ataca montado. +1 na Perícia de Adestrar animais. (ø)
- **Curandeiro**: Ganha +1 na Perícia de Medicina. Caso já tenha a perícia: Ganha um Kit de primeiros socorros que pode ser usado para curar alvos sem usar magia. Cura 1d6 + Modificador de Conjuração. Ganha +1 slot do Kit ao pegar essa habilidade, começando com apenas 1. (×)
- **Combate Defensivo**: Quando é atacado e está portando uma Arma corpo a corpo, usa seu modificador de ataque como valor extra na P.D. 1 uso por turno. (ø)
- **Durável**: Ao ser curado recupera o máximo de pontos de vida possíveis de se recuperar. +1 Constituição. (ø)
- **Resiliente**: Ganha *Vantagem* em testes de Energia. +1 na Perícia de Energia (ø)
- **Esmagador**: Ao aplicar pressão sobre alguém para esmaga-lo, desde que coloque todo seu peso sobre o alvo, adicione +5 de dano por cada categoria de tamanho do seu personagem. (ø)
- **Habilidoso**: Dobra o bônus da perícia de valor mais alto que possua. 1× por Short Save (ø)
  - **Resolvido em 05/12/2026 pelo usuário:** "Safe Point" = Short Save, erro de digitação. Única ocorrência: habilidade Habilidoso (Combate e Interações) — corrigida para "1× por Short Save" no documento-mestre em 05/12/2026.
- **Líder**: Ganha a habilidade *Incentivo* com 1 uso por combate. (Aumenta o HP máximo de seus aliados em 1D10 até ei fim do combate) Todo turno um de seus aliados ganham *vantagem* para 1 teste a escolha. (ø)
- **Sentidos Aguçados**: Ganha *Vantagem* em testes de percepção e intuição. Especialize-se em *1* dos *5* sentidos, e dobre sua proficiência em percepção para perceber coisas com esse sentido. (ø)
- **Mente Afiada**: Ganha memória fotográfica, lembrando com exatidão e detalhismo tudo que vivenciou no último mês. Sempre sabe a hora exata até o sol se por ou nascer, assim como sempre sabe por onde é o norte. +1 inteligência *ou* Sabedoria.
- **Saltador**: Aumenta a distância do salto em 2m. Permite que pule o deslocamento total máximo, mesmo tendo apenas 1m de deslocamento restante. +1 força *ou* destreza.
- **Investida**: Consegue usar a ação *Golpe de investida* com qualquer arma. Permitindo que ataque tudo dentro de uma linha reta em sua distância total de deslocamento. Ganha +5 metros de Descolamento para ataques de investida.
- **Tradução**: +1 Em testes de perícias para desvendar Línguas. Além de conseguir *vantagem* nos mesmos. Caso possa ver a boca do alvo enquanto ele fala um idioma que entenda, você é capaz de interpretar o que ele diz ao ler seus lábios.
- **Matador de Magos**: Ao atacar um Alvo que esteja concentrado em uma Magia ele ganha *desvantagem* em manter a concentração, e você ganha *vantagem* para encerra-la. Ignora bônus em *P.D* vindos de Magias ou Truques. (ø)
- **Velocidade de Raciocínio**: +1 Em rolagens de acerto para magias. +1 Inteligência *ou* Sabedoria *ou* Carisma. (×)
- **Mestre do Escudo**: Ganha +1 de *P.D* nas *P.D* dos escudos. Permite Equipar 2 escudos médios ou menores, unindo suas *P.D*. Pode realizar a ação *Golpe de escudo* Que permite que você se choque contra um alvo em um ataque corpo a corpo e o empurre em 5m. (ø)
- **Resistência Mágica**: +3 Em testes para resistir a magias/truques de efeito ou dano. Ao ser afetado por magias de concentração ofensivas, o conjurador sempre reduz -1 no resultado de testes de concentração que fizer. (ø)
- **Combate Espiritual**: Ao efetuar ataques desarmados, aplica seu modificador de carisma ao dano, dando um dano necrótico com o segundo valor. Ganha *Vantagem* em testes espirituais. Desde influencias, até danos brutos. +1 Carisma (ø)
- **Estudioso**: Toda vez que falhar em um teste mental, pode rolar +1 vez com *vantagem* (ø)
- **Sábio**: Suas perícias de *Sabedoria* aumentam em +3 (ø)
- **Regeneração**: Recupera 1d4 de *P.V* por turno. +1 Em constituição (×)

Habilidades Marcadas com (×) podem ser escolhidas toda vez que ganhar uma habilidade. As marcadas com (ø) apenas 1 vez.
> Obs: Habilidades com a tag stakavel (×) que dão atributos extra, (Ex: +1 em X *ou* X) stakam os atributos e os outros bônus.
> Obs²: Habilidade stakaveis com 2 efeitos, stakam apenas aonde o indicador (×) está.

**Pendente / a confirmar:** há nomes repetidos entre sistemas — "Atleta" e "Sábio" existem como Habilidade e como Classe; "Mestre Marcial" (habilidade) usa Superioridade Marcial, mecânica do Guerreiro. O texto não diz se são a mesma coisa ou coisas distintas.

---

## 7. Categorias de Tamanho (Social e Roleplay, 29/11/2026)

Existem duas formas de categorizar tamanho. Uma para criaturas (Monstros e Seres Inumanos) E um para personagens (Seres Humanoides raças jogáveis).

| Categoria | Personagem | Criatura |
|---|---|---|
| Minúsculo | 30cm+ | 10cm+ |
| Pequeno | 1m+ | 1m+ |
| Medio | 1.5m+ | 1.5m+ |
| Alto | 1.7+ | 2m+ |
| Grande | 1.9+ | 3m+ |
| Enorme | 2.1m+ | 5m+ |
| Gigante | 3m+ | 10m+ |
| Colossal | 5m+ | 50m+ |

Obs: 8 Categorias de tamanho, cada uma pode influenciar em algumas habilidades ou escalas. Naturalmente definem algumas coisas.

- **Dano de Queda**: Para cada categoria de altura acima de "Médio" recebe +1d10 de dano de queda. Mas necessita de +25% da altura necessária para tomar aquele dano por categoria. (Ex: Uma queda de 10m causa 2d10 de dano. Um personagem Alto precisa cair de 20 metros para receber esses 2d10, mas com o acréscimo recebe 3d10).
- **Passagem por obstáculos**: Criaturas menores que médias podem passar por espaços apertados ou túneis. Visto que um espaço que caiba uma criatura média+ não é considerado "espaço apertado".

---

## 8. Sistema de Combate (Combate e Interações, 01/12/2026)

- **Teste de Resistencia**: Em um combate, ao passar em um teste de P.D, você não recebe dano, seja por que desviou ou defendeu aquele ataque. Existem ataques que não podem ser defendidos e ataques que não podem ser esquivados, então independente do resultado do teste, se não realizar a ação corretamente ainda acertará. Por outra parte, quando algum efeito será aplicado em ti, e não possui forma física, não é a P.D que entra em jogo, e sim a "Resistência". Resistência não é um atributo, e sim uma "ação", cada golpe ou efeito exige um teste de resistência, que pode ser feito usando alguma perícia ou atributo puro, no mais, o que acontece se você passar ou não e qual atributo ou perícia é usada no teste, estará descrito na própria skill.
- **Resistencia e Imunidade**: Alguns alvos tem resistência a alguns danos físicos ou mágicos, assim como resistências. Nesse caso sempre ficará amostra na ficha "Resistência Ácido" ou "Resistência Cortante", etc... Para danos: Cortantes, Contundentes, Perfurantes, existem as resistências mágicas e não mágicas, onde só resistem a esse tipo de dano quando dado por magia, ou dado por qualquer outra fonte. É possível que tenham ambas. Quando um alvo possui alguma resistência ele recebe apenas 1/2 do dano dessa fonte. Em casos de imunidade, segue a mesma lógica de dano mágico e não mágico, porém a redução é de 100% do dano. Obs: Assim como Resistências e Imunidades, existem alvos que possuem "Fraqueza", recebem 2× aquele tipo de dano.
- **Ataque e Defesa**: Ao atacar alguém você realiza um teste de ataque ou acerto. Esse teste define se acertou, errou, ou se foi crítico, usando um D20 (Dado de 20 lados) + Modificador de ataque. Caso o resultado do dado (sem o modificador) seja 20, você gera um acerto crítico, dobrando o dano total. Caso seja 1, você erra, independente da P.D do alvo ou da intenção de defender. Em contra partida o oponente usa sua P.D passivamente, caso o resultado de seu teste de ataque/acerto, supere a P.D do alvo você acerta, se não, o oponente pode escolher entre esquivar ou defender. Obs: Se o alvo não tiver a intenção de defender ou esquivar do seu ataque, o teste não é necessário e a P.D dele não entra em vigor, salvo em casos de falha crítica (resultado 1 no ataque) Mas o atacante ainda pode realizar o teste para tentar um crítico.
- **Dano**: Após realizar um teste de ataque/acerto, e acertar, você girará o dano, o dano varia de acordo com o ataque:
  - *Corpo a Corpo desarmado*: 1 + modificador de força.
  - *Arremesso*: Modificador de força.
  - *Armado*: Dano da arma + Modificador de Ataque.
  - *Magia*: Dano da Skill × Nível do P.M + Modificador de conjuração.
  - O dano é descontado totalmente do H.P do alvo, caso ele tenha resistência ou imunidade, será descontado o valor descrito.
- **Ações**: Cada personagem tem um número específico de ações por turno (/Atributos). Ações são "ilimitadas" dentro dessa quantidade específica, você pode usar todas suas ações para fazer o mesmo movimento, ou vários, mas há algumas que tem limitações específicas.
  - *Ataque*: Apenas 1/4 das suas ações totais podem ser ataques.
  - *Defesas e Esquivas*: Não possuem limites, mas se estiver sem mais ações naquele turno não pode esquivar ou defender, ignorando os testes de ataque. Efeitos que possuem testes de resistência quando acertados são passivos, então não requerem ações.
- **Ordem de Ações**: Ações são imutáveis, você não pode voltar em uma ação já realizada naturalmente, e nem bloquear ações feitas no passado com contra medidas. Por exemplo: Você realiza um ataque e se afasta, o alvo passa no teste e se defende. Você não pode mudar o turno passado, aonde atacou e se afastou, para realizar um ataque ou fazer outra ação como resposta a ele ter defendido. Da mesma forma ele não pode mudar a forma de ter escapado do ataque para realizar outra ação. Ponto Importante: Por isso todas as ações são feitas de forma sequencial, e se as suas próximas ações dependem do acerto da primeira, pense bem antes de fazer, pois se a primeira falhar todas as outras serão anuladas. A não ser que sejam ações independentes.
- **Reações**: Já que entendemos que não se pode desfazer o que está feito, como você lida com o improviso e a surpresa? Simples! Com reações. Reações são ações específicas que respondem a ações oponentes, elas contam no seu limite por turno de ações, mas não podem ser evitadas sem habilidades muito específicas para isso. Entre essas, estão:
  - *Ataque de Oportunidade*: Um ataque que pega o oponente desprevenido quando ele sai do alcance corpo a corpo. Causa apenas o dano da arma, sem modificadores ou bônus, e não pode ser evitado. Para evitar um oponente deve se afastar de você com a ação *Separar-se*, que é uma ação de movimento normal, porém custa 2 ações.
  - No mais, algumas ações de classe ou Magias/Skills usam do esquema de reação para agir. Só se pode usar 1 reação por turno.
- **Armas e Armaduras**: Armas possuem um dano base, cujo é somado ao modificador de um de seus atributos. Sempre descrito na ficha do item. Já armaduras, possuem uma P.D base, que se soma as outras peças. Ao vestir uma armadura com P.D base, o +10 da sua P.D sem armadura é desconsiderado assim como seu modificador de destreza, passando a usar apenas os P.D somados das peças da armadura. Salvo em casos que na própria armadura é dito que considera o modificador de destreza, ou de qualquer outro atributo.

---

## 9. Armas (Combate e Interações, 30/11/2026)

### Categorias
Armas Possuem categorias que definem algumas funcionalidades, usos, e perícias marciais, pois certas classes ou raças possuem periciais marciais com categorias específicas.

- **Armas Simples**: Quaisquer arma sem encantamento ou habilidade, ou que não sejam únicas.
- **Armas Únicas**: Armas com efeitos ou encantamentos específicos. Normalmente são armas especiais de criaturas, ou personagens, feitas sob medida.
- **Armas de 1 mão**: Armas que são manuseadas com 1 mão. Pode-se equipar 2 e dar 1 ataque extra por ataque, que aplica apenas o dano da arma sem modificadores.
- **Armas de 2 mãos**: Armas que são usadas com as duas mãos.
- **Armas Amanuais**: Armas que exigem um manuseio específico, como ser manuseada por tentáculo, pela boca, por uma cauda, etc...
- **Armas Leves**: Armas que não necessariamente necessitam das duas mãos, ou de apenas uma, apenas que tem um peso reduzido. Mesmo assim não se pode usar 2 armas enquanto empunha uma dessas.
- **Armas Médias**: Armas com peso mediano, da mesma forma não podem ser equipadas 2 armas enquanto empunha uma dessas, mas não possui categoria leve e nem pesada.
- **Armas Pesadas**: Armas com a categoria pesada são usadas com as duas mãos naturalmente. Não se pode usar uma arma secundária junto a essa.
- **Armas Muito Pesadas**: Exige todo o corpo para realizar um ataque devido ao enorme peso da arma, logicamente não se pode usar uma arma secundária junto a essa. Tem uma vantagem no dano de arremesso.
- **Armas Pequenas**: Armas de tamanho pequeno. Não garante que se possa usar uma arma secundária junto a essa.
- **Armas Medianas**: Armas com tamanho longe do pequeno e longe do grande. Não se pode usar armas secundárias junto a essa.
- **Armas Grandes**: Armas com tamanho avantajado. Não se pode usar armas secundárias junto a essa pois naturalmente são usadas com as duas mãos. Possuem um alcance maior em ataques corpo a corpo +1m.
- **Armas corpo a corpo**: Armas que atacam no alcance corpo a corpo, que por base é 1.5m.
- **Armas médio alcance**: Armas com alcance maior que 1.5m mas menores que 3m.
- **Armas longo alcance**: Alcance maior que 3m. Atacam com *desvantagem* no alcance corpo a corpo ou médio alcance.
- **Armas Marciais**: Qualquer arma com ataque físico "corpo a corpo".
- **Armas Improvisadas**: Ao usar qualquer coisa do ambiente como arma, uma mesa, uma cadeira, um galho, é considerada uma arma improvisada. Causa 1d4 de dano + Modificador de força.
- **"Arma"**: O nome da categoria não é este. Essa categoria consiste no nome da arma em si, qualquer tipo de arma pode gerar uma categoria, como "Espadas curtas" ou "Foices". A categoria sempre generaliza mas específica o tipo, por exemplo invés de por apenas "Espadas" será "Espada + Tipo de espada". Nomes únicos e Funções não entram como categoria, por exemplo "FrostBlade Matadora de Dragões" Não é uma categoria, e sim um nome e um título, a categoria seria: "Espada Longa".

> Obs: As categorias na prática podem funcionar da mesma forma, e não precisam ser sempre específicas. Uma espada igual a outra pode ter categorias de Espada Curta e Arma corpo a corpo, como categorias de Arma Leve e Arma de duas mãos. A categoria não influencia no tipo da arma, e sim o tipo da arma decide quais categorias você pode escolher. Uma arma não pode ter todas as categorias, ou não ter categoria nenhuma.

### Raridade
Não são categorias que ficam listas, e sim "títulos" íntimos da arma ou item em si. Cada raridade possui capacidades e liberações únicas:

- **Comuns**: Possui 1 slot de Categoria. 0 Encantamento / Efeito.
- **Rara**: 2 Slots de categoria. 1 Encantamento / Efeito.
- **Épica**: 2 Slots de categoria. 2 de Encantamento / Efeito.
- **Lendária**: 3 Slots de categoria. 3 De Encantamento / Efeito.
- **???** (o texto termina com "???" após Lendária — **Pendente / a confirmar:** há uma raridade acima de Lendária ou a lista termina aí?)

---

## 10. Perigos da Natureza (Combate e Interações, 29/11/2026)

Dano causado por acidentes, ou causas naturais. Aqui estão listados apenas alguns para grau de comparação ou ajuda narrativa, não quer dizer que não existam outras formas.

- **Dano de Queda**: Altura mínima: 5m. Quem cair dessa altura recebe 1d10 de dano contundente ao acertar o chão. Aos 10m recebe 2d10. A partir dos 10 metros, de 10 em 10 é adicionado 1d10 no dano final, até o máximo de 20d10. Acima disso o H.P zera automaticamente e pode ser aplicado o efeito de *Esmagamento* ou *Desmembramento*.
- **Dano de Sufocamento**: Causado por afogamento ou soterramento. Não recebe dano, faz um teste todo turno para saber se consegue manter o ar seguro, se não, o HP é zerado automaticamente.
- **Dano por Incêndio**: Dano por fogo natural ou lava fervente. Se algo estiver pegando fogo e passar por cima recebe 1d4 de dano de fogo a cada metro deslocado sobre superfície incendiada, em caso de magma recebe 10d8 por metro. Caso entre em uma chama ou incêndio, recebe 1d10 por metro, em caso de lava, 20d8 por metro percorrido ou mergulhado em lava.
- **Dano por Desabamento**: Quando algo despenca sobre você, e não foi arremessado, você recebe 1d8 de dano contundente por metro de queda antes de lhe atingir. Aumenta 1d8 por categoria de tamanho abaixo de alto (contando médio). Recebe -1d8 de dano por categoria de tamanho acima de Alto.
- **Dano por Tempestade**: Os aspectos de um temporal também podem lhe afetar. Você faz um teste de Energia todo turno para resistir a Hipotermia quando o ambiente estiver abaixo de 0°c ou em nevasca. Caso falhe, perdera 75% do deslocamento, e recebera desvantagem em todos os testes físicos. Também recebera 1d8 de dano frio por turno até se aquecer. Um raio também pode lhe atingir, causando 10d10 de dano elétrico.

---

## 11. Sistema de Magia (Combate e Interações 29/11/2026 e Magias 02/12/2026 — texto repetido nos dois grupos)

### Níveis de Magia
Os Níveis de Magia competem ativamente com a quantidade de Pontos distribuídos. Voçê categoriza seus pontos por nível de magia. Ex:
> 10 pontos totais = 5 P.M de Nível 1 / 3 de nível 2 / 2 de nível 3.
O nível da magia Conjuradora vai depender totalmente de você conseguir distribuir pontos até lá.

**Regras**:
- Não é possível por pontos a mais em um nível superior quando comparado a um inferior. Somente uma quantidade menor ou igualada. Ex:
> 10 pontos totais = 4 nível 1 / 2 nível 2 / 2 nível 3 / 1 nível 4 / 1 nível 5.
Nesse caso está correto, pois não há um nível superior com mais pontos que um nível menor. Apenas quantidades igualadas, que são permitidas.
- Não é possível, naturalmente, acumular mais de 2 níveis com a mesma *QUANTIDADE DE PONTOS*. Ex:
> 15 Pontos totais: 5 nível 1 / 5 nível 2 / 5 nível 3
Nesse caso, só seria possível colocar 4 ou menos pontos para magias de nível 3, pois já há 2 níveis com 5 pontos distribuídos.

### Dano Mágico
O dano da magia é prescrito, possuindo um valor base que é multiplicado pelo nível da magia. Uma magia naturalmente vem no nível 1, e o P.M do nível que você usa ela decide seu aumento de poder.

Ex: *Míssel mágico nível 1* = 1d6 de dano mágico. (Custo: 1P.M nível 1)
*Míssel Mágico nível 2* = 2d6 de dano mágico. (Custo: 1P.M nível 2)
*Míssel Mágico nível 3* = 3d6 de dano mágico. (Custo: 1P.M nível 3)
...
*Míssel Mágico nível 7* = 7d6 de dano mágico. (Custo: 1P.M nível 7)

Magias interagem de diferentes formas com o nível usado. Também existem magias que só serão possíveis de se usar já em níveis mais altos, ou que não mudam nada ao passar dos níveis, apenas o P.M usado. Em caso de dúvidas, conferir com a moderação, no mais, casos diferentes dos descritos aqui estarão especificados na descrição da magia.

> **Pendente / a confirmar:** "Míssel mágico" é usado como exemplo, mas não aparece em nenhuma lista de magias catalogadas.

### Tipos de Magia
As magias atuam em diferentes tipos, cada tipo possui propriedades únicas que descrevem o funcionamento da magia.

- **Abjuração**: A negação ou renuncia. Magias desse tipo geralmente são defensivas, protetoras e anuladoras de efeitos e danos.
- **Invocação**: A mudança ou criação. Magias de conjuração normalmente são Invocações de criaturas ou matéria, teletransporte ou telecinese.
- **Ilusão**: Disfarce e ilusão. Magias dessa categoria são perspicazes e ardilosas. Algo entre miragem e clone.
- **Adivinhação**: Obter conhecimento, ler mentes ou prever o futuro. Magias assim são focadas na percepção ou na leitura de alvos.
- **Evocação**: Um chamado ou pedido. Manipulação de energia pura. Magias focadas em cura ou em causar dano massivo. A maioria das magias elementais se encontram aqui.
- **Transmutação**: Mudar e transformar. Magias assim são capazes de alterar a estrutura física ou química de um Objeto ou ser. Como Transformação ou Regeneração.
- **Encantamento**: O convencimento e a beleza. Magias que alteram a mente, controlam ou aplicam efeitos a pessoas e monstros, como magias de Paralisar, ou Incendiar.

Uma magia pode ter até 2 tipos, mas nunca na mesma proporção. Por exemplo uma magia que causa dano mágico e paralisa um alvo, prevalece a paralisia, então ela seria predominantemente "Encantamento" e como categoria secundária "Evocação".

### Tipos de Conjuração
Formas de uma magia ser conjurada ou se manter funcionando, não relacionado a seu efeito prático, e sim a forma que é confeccionada.

- **Truques**: Truques são magias Inatas de raças específicas, ou magias com gastos tão baixos que chegam a ser irrisórios, por tanto não gastam pontos de magia. Por esse motivo eles também não evoluem, afinal não são desenvolvidos o bastante para se aumentar seu poder. (Não gastam P.M e não escalam efeito ou poder).
- **Ativas**: O tipo simples e direto, você simplesmente casta a magia e usa seu efeito. Magias desse tipo podem ter duração de tempo específico, serem de uso instantâneo, ou qualquer outra coisa. É o tipo mais versátil e comum.
- **Concentração**: Magias de concentração permanecem ativas até o fim da Run, desde que se mantenha concentrado. Ao enfrentar alguma adversidade, como receber dano ou ser movido a força por escorregar ou ser empurrado, seu personagem passa por um teste de concentração 1D20. O resultado combate diretamente o resultado inimigo, onde ambos giram um teste. Caso em sucesso, se mantém concentrado. Não é possível se concentrar em mais de 1 magia naturalmente. Não é possível iniciar um combate já concentrado, deve conjurar a magia durante o mesmo. Magias de concentração que marcam alvos, não mudam de alvos, se manter concentrado só vai manter aquela magia ativa naquele alvo.
- **Ritual**: Magias de ritual não tem tempo definido, você conjura ela no início do dia e ela fica ativa até o fim do próximo Save. Ao realizar uma atualização de ficha deve-se informar a realização do ritual. Os P.M são descontados "permanentemente".
- **Passivas**: Magias passivas de fato são raras. O que existem aos "montes" são efeitos mágicos passivos (que estão sempre funcionando) ou efeitos passivos ganhos ao cumprir alguma condição, como ao equipar um item mágico ou cumprir certa ação.

> *Em desenvolvimento...* (anotação original ao fim desta seção)

### Espaços de Magia (Magias, 05/12/2026)
Espaços de Magia são diferentes de P.M. Espaços de Magia consistem em quantas magias seu personagem pode aprender, e dependem totalmente da classe. Sua classe ditará quais tipos de magia pode aprender e quantas magias pode aprender a cada nível. Classes sem espaços de magia podem produzir P.M, mas não podem escolher ou aprender magias.

> **Pendente / a confirmar:** nenhuma classe tem seus Espaços de Magia quantificados nos arquivos — nem mesmo o Guerreiro, cuja trilha está detalhada.

### Modelo de Skill (magias)
"Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:"

### Magias já citadas (Magias, 02/12/2026)
- Teia
- Chama Sagrada
- (um item em branco)

> **Pendente / a confirmar:** "Teia" não tem entrada própria nas listas de magias — só aparece como ação racial dos Entopos Aracne (ver seção 13). "Chama Sagrada" aparece como truque e como habilidade racial dos Teogênitos.

---

## 12. Magias — Catálogo (Magias, 05/12/2026)

Listados os Spam base de cada magia, cada um contém uma lista de todas as Magias catalogadas naquele específico tópico. Use "/Nome da magia" para expandir a pesquisa.

Magias Estão em listas específicas por categoria e sentido prático. O que significa que, se uma magia de fogo é uma magia de Ilusão, ela entrará em "fogo", mas se o fogo é só um detalhe menos importante que a ilusão em si, então ela entrará em "ilusão". Ou seja, magias similares podem existir em todas as categorias, não significa que não pertencem a outras. Esse "livro" é apenas um catálogo.

**Categorias anunciadas no índice:** 🎩 Truques, 🔥 Fogo, ❄️ Gelo, ☣️ Ácido, 🤢 Veneno, ⚡ Elétrico, ✨ Radiante, ☠️ Necrótico, 🌊 Aquático, ⛰️ Terrestre, 💨 Vento, 🌱 Planta, 💥 Energia, 🧠 Psíquico, 🛡️ Abjuração, 👁️ Ilusão, 🔯 Invocação, ⚗️ Transmutação, 🔮 Adivinhação, 🚹 Encantamento, ❇️ Cura. (Decisão do usuário em 05/12/2026: as categorias Contundente, Cortante e Perfurante foram EXCLUÍDAS do Spam — dano contundente, cortante e perfurante continua existindo apenas dentro das outras categorias, sem lista própria.)

**Total catalogado: 286 entradas** (20 Truques + 15 Fogo + 16 Gelo + 5 Ácido + 4 Veneno + 8 Elétrico + 3 Radiante + 18 Necrótico + 17 Aquático + 16 Terrestre + 16 Vento + 16 Planta + 13 Energia + 18 Abjuração + 5 Psíquico + 17 Ilusão + 17 Invocação + 15 Transmutação + 18 Adivinhação + 16 Encantamento + 13 Cura), das quais 1 está sem nome (Gelo, nível 5). **Todas as categorias anunciadas no índice têm lista própria.** (Dano psíquico adicionado pelo usuário em 06/12/2026 — existia como tipo de dano esquecido; a categoria 🧠 Psíquico entra no índice entre Energia e Abjuração.) Necrótico, Aquático, Terrestre, Vento, Planta e Energia estão DEFINITIVOS desde 05/12/2026 e Abjuração, Psíquico, Ilusão, Invocação, Transmutação e Adivinhação desde 06/12/2026 e Encantamento e Cura desde 07/12/2026 (ver abaixo).

### 🎩 Truques (20) — não gastam P.M, não upam com nível
Listados aqui os truques independente de seus tipos de dano ou categorias.

- **0 - Raio de fogo** — Descrição: Dispara um feixe de fogo no alcance de 10m. Efeito: Causa 1d10 de dano de fogo. Detalhes: Não upa com nível.
- **0 - Raio de Gelo** — Descrição: Dispara um feixe congelante no alcance de 10m. Efeito: Causa 1d10 de dano de gelo. Detalhes: Não upa com nível.
- **0 - Toque Chocante** — Descrição: Elétrifica a mão para atacar no alcance corpo a corpo. Efeito: Causa 1d10 de dano elétrico. Detalhes: Não upa com nível.
- **0 - Bolha Ácida** — Descrição: Estoura uma bolha de ácido em um alcance de 3 metros. Efeito: Causa 1d4 de dano ácido. Detalhes: Não upa com nível.
- **0 - Jato de veneno** — Descrição: Dispara um jato de veneno em 5m. Efeito: Causa 1d6 de dano de veneno. Detalhes: Não upa com nível.
- **0 - Sino da Morte** — Descrição: Badala um som mortal que faz um pilar de energia necrótica descer o céu em 1 alvo dentro de 10m. Efeito: Causa 1d12 de dano necrótico. Detalhes: Não upa com nível.
- **0 - Toque Mortal** — Descrição: Toca alguém e canaliza energia necrótica, apodrecendo o local. Efeito: Causa 1d6 de dano necrótico, mas impede cura no próximo turno. Detalhes: Não upa com nível.
- **0 - Chama Sagrada** — Descrição: Incendeia um alvo com uma chama brilhante e radiante. Efeito: Causa 1d10 de dano Radiante em um alvo em 10m. Detalhes: Não upa com nível.
- **0 - Jato D'água** — Descrição: Dispara um jato dagua pressurizado em uma área de 5 metros. Efeito: Causa 1d10 de dano perfurante em 10m. Detalhes: Não upa com nível.
- **0 - Baixo Eco** — Descrição: Golpeia o solo e cria um estrondo em 3m. Efeito: Reduz o deslocamento de alvos dentro do alcance em 3 metros pelo próximo turno. Detalhes: Não upa com nível.
- **0 - Golpe Trovejante** — Descrição: Vibra o ar a uma intensidade sonora, criando um estrondo ao golpear fisicamente. Efeito: Causa 2d6 de dano Cortante no alcance corpo a corpo. Detalhes: Não upa com nível. Pode ser usado em conjunto com outras armas.
- **0 - Chicote de Vinha** — Descrição: Cria uma vinha espinhosa e golpeia um alvo a 10m. O puxando 5m na sua direção. Efeito: Causa 1d4 de dano perfurante. Detalhes: Não upa com nível.
- **0 - Esfera de Ki** — Descrição: Dispara uma esfera do tamanho da palma de mão em 10m. Efeito: Causa 1d10 de dano de Energia. Detalhes: Não upa com nível.
- **0 - Proteção contra Armas** — Descrição: Encanta um aliado a 10m e o da resistência a dano cortante, perfurante e contusão. Efeito: Dá resistência a danos físicos a 1 alvo pelo próximo turno. Detalhes: Não upa com nível.
- **0 - Luzes** — Descrição: Gera uma esfera de luz flutuante. Efeito: Ilumina o local em 10m. Detalhes: Não upa com nível.
- **0 - Amizade** — Descrição: Força uma amizade entre duas pessoas. Efeito: Dá *Vantagem* em testes de carisma entre 2 alvos no próximo turno. Detalhes: Não upa com nível.
- **0 - Mão mágica** — Descrição: Gera uma mão de energia pura que faz tarefas simples. Efeito: Possui 1 slot de inventário fixo. 0 de força, 0 de constituição. É destruída por qualquer golpe, pode atacar com dano puro de arma, mover objetos, ou arremessar objetos a 5m. Possui um deslocamento turno de 10m. Detalhes: Não upa com nível. A mão fica conjurada até o fim da "Run".
- **0 - Ilusão menor** — Descrição: Cria uma ilusão pequena ou miragem no campo de batalha. Efeito: Exige um teste de Manipulação por turno a quem interage com ela. Quem falha acredita em sua existência. A ilusão dura 3 turnos. Detalhes: Não upa com nível.
- **0 - Criar Chama** — Descrição: Cria uma chama flutuante sobre a mão. Efeito: Cria uma fonte de fogo na palma da mão que ilumina em 5m. Pode dispara-la, causando 1d6 de dano de fogo. Detalhes: Não upa com nível.
- **0 - Ofensa Viciosa** — Descrição: Insulta alguém veementemente. Efeito: Impõe desvantagem em rolagens de ataque de 1 alvo no próximo turno. Detalhes: Não upa com nível.

### 🔥 Fogo (15)
- **1 - Mãos em Chamas** — Descrição: Incendeia suas mãos incendiando ao golpear. Efeito: Causa 1d4 de dano de fogo ao realizar ataques corpo a corpo Por 2 turnos. Detalhes: +1d4 de dano de fogo por nível. Magia de Transmutação.
- **1 - Raio Ardente** — Descrição: (vazia no original). Efeito: Dispara 1 raio de calor em 20m, causando 1d6 de dano por raio. Detalhes: +1 Raio de calor por nível. Magia de Evocação.
- **1 - Controlar Chama** — Descrição: Você escolhe uma chama não mágica que possa ver, em um tamanho máximo de 1m. Efeito: Você pode fazer uma dessas ações por uso: Aumenta o tamanho da chama em 1m. Extingue a chama completamente naquele espaço. Faz formas simples e imprecisas de animais e objetos inanimados que permanecem por 5 turnos. Reduz ou expande a iluminação dela em 2m. Muda a cor dela, ou ambos. Detalhes: Não upa com nível. Pode convocar múltiplos efeitos ao realizar usos consecutivos da magia. Magia de Transmutação.
- **2 - Bola de Fogo** — Descrição: Dispara uma bola de fogo ardente que explode no acerto. Efeito: Causa 2d10 de dano de fogo em até 10 metros de alcance, em uma área de 3m no acerto. Detalhes: 1d10 de dano / +1m de área por nível. Magia de Evocação.
- **1 - Armadura de chamas** — Descrição: Cria uma armadura de fogo que sobrepuja suas vestimentas, explodindo ao ser destruída. Efeito: Lhe 1d4 de H.P extra. Quando esse H.P extra é zerado ela explode e causa 1d4 de dano de fogo em 3 metros. Exige concentração para ser mantida. Detalhes: +1d4 de H.P / +1d4 de dano por nível. Magia de Abjuração.
- **3 - Canhão de Plasma** — Descrição: Gera um flash de luz em um cone que queima. Efeito: Em um cone de 3m dispara um feixe de plasma que causa 3d6 de dano de fogo. No escuro ele causa 1d6 adicional. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **1 - Arma de fogo** — Descrição: Cria uma arma leve similar a uma cimitarra que ocupa seu slot de arma. Efeito: Ganha uma arma que causa 1d20 de dano de fogo. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Invocação.
- **4 - Coluna de fogo** — Descrição: Cria um pilar de fogo que vira obstáculo no cenário. Efeito: Em até 20m, cria um pilar de fogo em uma área de 2m com 5m de altura, que causa 4d4 de dano de dano de fogo a quem encostar. Exige concentração para ser mantida. Detalhes: +2m de dimensão / +1d4 de dano por nível. Magia de Invocação.
- **1 - Miragem Solar** — Descrição: Gera uma onda de calor que distorce a imagem criando miragens no local. Efeito: Em uma área de 10m a partir de ti, cria uma zona de calor que impõe 1d6 de penalidade em teste de ataque a alvos que estão dentro. Resistência/Imunidade a fogo corta pela metade/anula o efeito de penalidade. Dura 3 turnos. Detalhes: Não upa com nível. Magia de Ilusão.
- **5 - Olhos Laser** — Descrição: Dispara um feixe de calor pelos olhos em linha reta. Efeito: Dispara laseres dos olhos quando foca os olhos em algo ou alguém. Alcança 15m e causa 3d8 de dano de fogo +1d6 de dano de energia. Causa dano ao próprio usuário se for usado mais de 1 vez por turno. Detalhes: +2d8 de dano de fogo por nível. Magia de Evocação.
- **1 - Presságio do calor** — Descrição: Lê a fumaça e descobre quando e como virá uma ataque de fogo. Efeito: Ao ler a forma da fumaça ganha resistência a fogo no próximo turno. Detalhes: Não upa com nível. Magia de Adivinhação.
- **6 - Mar de chamas** — Descrição: Incendeia uma grande área com uma onda de fogo. Efeito: Gera uma onda de fogo partindo de ti que cobre uma área de 30m. Causa 6d10 de dano de fogo a todos. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **1 - Em chamas** — Descrição: Incendeia um alvo em vista desde que porte algum material inflamável. Efeito: Aplica 2 níveis de "calor" em um alvo a vista. Todo turno o alvo recebe a quantidade de níveis de calor em dano de fogo. Pode acumular indefinidamente. A contagem reseta se ele for congelado ou receber dano de gelo. Detalhes: Não upa com nível. Magia de Encantamento.
- **9 - Sol Cruel** — Descrição: Conjura uma esfera de fogo que que evapora água e queima inimigos no caminho, como um mini sol. Sumindo após. Efeito: Causa 9d10 de dano de fogo em linha reta por 10m, com um diâmetro de 3m. Aplica 5 níveis de "calor" em sobreviventes. Detalhes: +9d10 de dano por nível. Magia de Invocação.
- **10 - Atomic** — Descrição: Cria uma explosão enorme que ergue um "cogumelo" de chamas no centro, aniquilando terrenos. Efeito: Dispara uma pequena esfera que explode ao atingir algo, criando uma explosão que alcança 100m. Causa 10d20 de dano de fogo. Caso o alvo passe em um teste de destreza recebe 1/2 do dano. Detalhes: Não upa com nível.

### ❄️ Gelo (16)
- **1 - Flecha de Gelo** — Descrição: Dispara uma lâmina de gelo que se expande em estacas ao acertar. Efeito: Causa 1d6 de dano de gelo a 1 alvo em até 10m. Cria uma superfície de gelo no chão em 3m, que reduz a mobilidade dos alvos em 50%. Detalhes: +1d6 de dano por nível. Magia de Invocação.
- **1 - Congelamento** — Descrição: Congela água ou objetos ao toque. Efeito: Congela líquidos ou objetos em um espaço de até 1m. Criando uma superfície de gelo ou congelando água. Pode ser descongelado por dano de fogo de nível superior ou depois de 5 turnos. Detalhes: +1m por nível. Magia de Transmutação.
- **1 - Patins de gelo** — Descrição: Invoca patins para deslizar sobre a superfície. Efeito: Concede +2m de deslocamento por 3 turnos. +10 em terrenos congelados. Detalhes: Não upa com nível. Magia de invocação.
- **1 - Molde de gelo** — Descrição: Cria estátuas ou estruturas simples de gelo. Efeito: Cria objetos de até 1m. Criando um bloco de gelo ou uma estátua. Pode ser descongelado por dano de fogo de nível superior ou depois de 5 turnos. Detalhes: +1m por nível. Magia de invocação.
- **1 - Luz da geada** — Descrição: Dispara uma onda luminosa gélida em cone. Efeito: Causa 1d10 de dano de gelo em 3m. Aplica 1 nível de congelamento. Congelamento diminui em 1m por nível o deslocamento do alvo, até que esteja próximo de uma fonte de calor, e não esteja em contato com gelo. Detalhes: +1d4 de dano por nível. Magia de Evocação.
- **2 - Clima frio** — Descrição: Resfria uma área, causando calafrios e tremedeira nos presentes. Efeito: Diminui a P.D dos afetados em -1 enquanto estiverem na área de 3m. Requer concentração para manter a área resfriada. A área resfriada te segue por onde andar. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Armadura de Gelo** — Descrição: Cria uma armadura gelida que sobrepuja suas vestes. Explodindo ao ser destruída. Efeito: Lhe dá +1d4 de H.P extra. Quando esse H.P extra for zerado ela explode causando 1d4 de dano de gelo a alvos em 3m. Exige concentração para ser mantida. Detalhes: +1d4 de H.P/ +1d4 de Dano por nível. Magia de Abjuração.
- **3 - Cone de Frio** — Descrição: Dispara uma mini nevasca em cone. Efeito: Causa 4d6 de dano de frio e aplica 1 nível de congelamento em 3m. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **1 - Clone de Gelo** — Descrição: Cria uma miragem de neve e vento. Efeito: Alvos que não passarem em testes de Percepção atacam o clone miragem. Alvos que tocarem no clone passando por ele ou com ataque corpo a corpo sofrem 1 de congelamento. Necessário concentração para manter a miragem. Detalhes: Não upa com nível. Magia de ilusão.
- **4 - Martelo de gelo** — Descrição: Desce do alto um cubo massivo de gelo que causa dano em alvos. Efeito: O cubo surge e desce de 5m de altura, e causa 2d10 de dano contundente + 2d8 de dano de gelo a alvos em um raio de 3m. Em 10m de alcance. Detalhes: +1d8 de dano de gelo por nível.
- **1 - Devolução gélida** — Descrição: Prevê um golpe se aproximando e protege o local com uma pequena camada de gelo. Efeito: Usa sua reação para congelar o local que será atingido com um golpe, lhe dando +1 de P.D para resistir àquele golpe. Detalhes: Não upa com nível. Magia de Adivinhação.
- **5 - [SEM NOME]** — Descrição: Devolve um golpe com uma espetada de gelo que cresce do chão e contra ataca. Efeito: Usa sua reação para invocar uma estaca de gelo do chão em 1.5m que contra ataca um golpe recebido, causando 3d10 de dano de gelo. Detalhes: +2d8 de dano por nível. Magia de invocação. **Pendente / a confirmar:** o nome da magia.
- **6 - Era do Gelo** — Descrição: Congela uma grande área, criando um verdadeiro cataclisma de frio e inverno. Efeito: Congela uma área de 60m, criando uma imensa superfície de gelo. Detalhes: não upa com nível. Magia de Transmutação.
- **1 - Escudo de gelo** — Descrição: Cria um escudo gélido astral que tem protege de dano de gelo e frio. Efeito: Cria uma marca de escudo gélido em algum lugar do corpo. Lhe dá resistência a dano de gelo, mas some com ataques de fogo. Exige concentração para se manter. Detalhes: Não upa com nível. Magia de encantamento.
- **6 - Nevasca** — Descrição: Cria uma tempestade de gelo em uma grande área, gerando chuva de granizo. Efeito: Causa 10d10 de dano de gelo em uma área de 30m. Alvos que passam em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Parede de gelo** — Descrição: Cria um iceberg colossal em forma de parede. Efeito: Cria uma parede de gelo com 20m de altura, que se estende por até 100m. Pode ser destruída por magia de fogo de nível menor. Some em 5 turnos. Detalhes: Não upa com nível. Magia de invocação.

### ☣️ Ácido (5)
- **1 - Derreter Armadura** — Descrição: Dispara um jato ácido que corrói a proteção do alvo. Efeito: Cria uma superfície ácida em volta do alvo ao acertar, reduzido a P.D dos alvos sobre ela em 2. Causa 1d4 de dano ácido no acerto. Detalhes: +1d4 de dano por nível. Magia de Evocação.
- **2 - Flecha Ácida** — Descrição: Dispara uma flecha de ácido que explode ao contato, cobrindo o alvo de ácido que queima e evapora no turno seguinte. Efeito: A flecha causa 4d4 de dano ácido ao acerto, no turno seguinte causa 2d4. Detalhes: +2D4 de dano por nível a flecha / +1d4 de dano por nível a explosão póstuma. Magia de Invocação.
- **2 - Derreter Parede** — Descrição: Pode dissolver uma parede com ácido. Efeito: Dissolve até 1m de parede. Detalhes: +1m por nível. Magia de Evocação.
- **5 - Armadura ácida** — Descrição: Se cobre com ácido, reduzindo sua defesa, mas adicionando um toque a mais de vingança. Efeito: Reduz sua P.D em 5 pontos, mas quem lhe acerta com ataque corpo a corpo recebe 3d10 de dano ácido. Exige concentração para se manter. Detalhes: +1d10 por nível. Magia de Abjuração.
- **10 - Corrosão Mágica** — Descrição: Usa sua reação para correr qualquer magia. Efeito: Anula magia de nível inferior as cobrindo de ácido. Pode anular magias de efeitos ou terreno cobrindo os alvos ou o próprio terreno. Anula/Desativa todas as magias presentes no alvo do ácido. 1 Alvo por uso. Detalhes: Não upa com níveis. Magia de Encantamento.

### 🤢 Veneno (4)
- **1 - Spray de veneno** — Descrição: Dispara um spray venenoso em cone que intoxica seus alvos. Efeito: Causa 1d12 de dano venenoso em 3m. Detalhes: +1d4 de dano venenoso por nível. Magia de Evocação.
- **1 - Raio da Doença** — Descrição: Dispara um feixe de veneno em linha reta que envenena o alvo acertado. Efeito: Causa 1d6 de dano venenoso em 1 alvo a 10m. Se o alvo falhar em um teste de Constituição, será envenenado por 1 turno. Alvos envenenados sofrem desvantagem em testes de Ataque e Perícia. Detalhes: +1d4 de dano por nível.
- **3 - Abraço do texugo** — Descrição: Produz anti corpos que combatem venenos invasores. Efeito: Ingere seu próprio veneno e ganha resistência a veneno e imunidade a condição envenenado. Exige concentração para manter. Detalhes: Não upa por nível. Magia de encantamento.
- **4 - Nuvem venenosa** — Descrição: Expande uma névoa de veneno pelo ambiente. Matando plantas e infectando alvos e a água. Efeito: Causa 3d6 de dano venenoso por turno em alvos em alvos a 15m em um raio de 5m. Exige concentração para manter a nuvem. Detalhes: +3d6 de dano por nível. Magia de Invocação.

### ⚡ Elétrico (8)
- **1 - Fio de Tensão** — Descrição: Dispara um pequeno relâmpago que se liga em um alvo e em você. Efeito: Causa 1d12 de dano elétrico ao acertar. Enquanto conectado pode ser ativo todo turno gastando apenas 1 ação e dando 1d12 de dano elétrico. Exige concentração para ser mantido, e uma distância máxima de 10m. Se não for ativo todo turno se dissipa. Detalhes: +1d12 de dano no primeiro acerto por nível. Magia de invocação.
- **1 - Invocar relâmpagos** — Descrição: Convoca uma pequena tempestade de relâmpagos em uma área. Efeito: Em até 20m conjura uma pequena chuva de raios que causam 1d10 de dano elétrico em um raio de 3m. A área fica eletrificada, e os raios podem ser chamados todo turno sem gastar P.M, apenas 1 ação, causando 1d10 de dano elétrico. Exige concentração para manter os relâmpagos ativos no local. Se não forem atraídos todo turno se dissipa. Detalhes: +1d10 de dano elétrico por nível.
- **3 - Raio em cadeia** — Descrição: Dispara um relâmpago em linha reta que se divide entre alvos próximos. Efeito: Em um alcance de 10m causa dano 10d8 de dano elétrico ao alvo principal. O dano se espalha em até 5 alvos a 1.5m do principal. Ao passar em um teste de destreza recebe 1/2 do dano. Acumula 1 ponto de estática. Detalhes: Não upa com níveis. Magia de Evocação.
- **3 - Em choque** — Descrição: Dispara um choque elétrico em um alvo que causa paralisia. Efeito: Em 5m dispara uma corrente elétrica em 1 alvo. Se ele não passar em um teste de constituição, sofrerá paralisia por 1 turno. Detalhes: +1 alvo simultâneo por nível.
- **4 - Biochoque** — Descrição: Da um choque corpo a corpo em um alvo que retarda seu metabolismo. Efeito: Da um choque que dá 4d6 de dano elétrico. Proibe o alvo de executar "Reações" por 1 turno. Acumula 1 ponto de estática. Detalhes: +1d4 de dano por nível.
- **6 - Relâmpago** — Descrição: Convoca um relâmpago poderoso que rasga os céus e desce encima de seu alvo. Efeito: Em 20m pode conjurar um relâmpago que causa 16D6 de dano elétrico em 1 alvo. Se ele passar em um teste de destreza recebe 1/2 do dano. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **1 - Estática** — Descrição: Eletrocuta um oponente com uma onda eletromagnética. Efeito: Em 3m acerta os alvos e acumula 3 pontos de estética neles. Cada ponto de estática aumenta o dano do proximo até no mesmo valor em dano elétrico. 1 ponto é perdido por turno. Detalhes: Não upa com nível. Magia de encantamento. **Pendente / a confirmar:** "pontos de estética" no original — provável erro de digitação para "estática".
- **10 - Éclair noir** — Descrição: Dispara uma carga elétrica de cor negra que diminui a vida útil do alvo. Efeito: Dispara uma carga raio no alcance de 5m. Se o alvo não passar em um teste de destreza, recebe 50 de dano elétrico, e o H.P total máximo do alvo é Reduzido no valor do dano até o fim do combate. Detalhes: Não upa com nível. Magia de Evocação.

### ✨ Radiante (3)
- **1 - Estrela Guia** — Descrição: Dispara um feixe de luz mágica. Efeito: Acerta 1 alvo com um disparo de luz que causa 4d6 de dano Radiante. Marca ele com "Estrela guia" o que faz o próximo ataque ter *Vantagem* contra ele. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **6 - Luz Lunar** — Descrição: Cria um feixe de luz lunar que abraça e queima um alvo. Efeito: Causa 6d10 de dano Radiante em um raio de 1m, como uma coluna de luz em um alvo. Pode ser mantido é movido usando 1 ação, causando metade do dano todo turno, ou o dano total caso alguém saia e entre no alcance novamente. Exige concentração para ser mantido. Detalhes: +1d10 de dano Radiante por nível. Magia de invocação.
- **6 - Raio Solar** — Descrição: Cria um raio solar em linha reta que cega e queima as Criaturas em seu caminho. Efeito: Dispara um raio a 18m de luz solar que aplica cegueira a todos que acertar, e causa 6d8 de dano Radiante. A partir desse momento você começa a brilhar, não pode reconjurar a magia sem gastar P.M, enquanto se mantiver sob a luz. Exige concentração para manter a reconjuração por turno. Detalhes: Não upa com nível. Magia de Evocação.

### ☠️ Necrótico (18) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as magias de Dano Necrótico, independente da Categoria ou nível. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:"

- **1 - Toque Vampiro** — Descrição: Toca um alvo e absorve sua vitalidade, causando dano conforme recupera vida. Efeito: Causa 1d6 de dano necrótico ao toque e recupera 1d6 de vida. Não pode ser usado mais de 1× por turno. Detalhes: +1d6 de dano / cura por nível. Magia de Evocação.
- **1 - Criar Ferimento** — Descrição: Toca um alvo e deteriora seu corpo criando feridas. Efeito: Causa 1d10 de dano necrótico em um alvo. Detalhes: +1d10 de dano por nível. Magia de Transmutação.
- **1 - Sussurro da Sepultura** — Descrição: Uma voz fria sussurra o nome do alvo no ouvido dele, vinda de lugar nenhum. Efeito: Causa 1d6 de dano necrótico a 1 alvo em 10m. O alvo tem desvantagem no próximo teste de ataque. Detalhes: +1d6 de dano por nível. Magia de Encantamento.
- **1 - Unhas da Podridão** — Descrição: Suas unhas crescem e apodrecem, deixando um toque que faz a carne murchar. Efeito: Causa 1d8 de dano necrótico ao toque. O alvo perde 2m de deslocamento por 1 turno. Detalhes: +1d8 de dano por nível. Magia de Transmutação.
- **1 - Olhar do Túmulo** — Descrição: Seus olhos ficam pretos e enxergam a vitalidade do alvo como uma chama fraca. Efeito: Causa 1d6 de dano necrótico a 1 alvo em 10m. Você descobre se o alvo está com menos da metade do HP. Detalhes: +1d6 de dano por nível. Magia de Adivinhação.
- **1 - Maldição da Fraqueza** — Descrição: Marca o alvo com um símbolo pálido que suga a força dos músculos dele. Efeito: Causa 1d6 de dano necrótico a 1 alvo em 10m. O alvo tem -1 em testes de Força por 2 turnos. Detalhes: +1d6 de dano por nível. Magia de Encantamento.
- **1 - Véu Fúnebre** — Descrição: Uma mortalha cinzenta cobre seu corpo por alguns instantes. Efeito: Você ganha +1 de P.D e resistência a dano necrótico por 2 turnos. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Fome da Terra** — Descrição: O chão sob o alvo apodrece e afunda, como uma cova aberta. Efeito: Causa 1d10 de dano necrótico a 1 alvo em 5m. O chão em 3m fica apodrecido e conta como terreno difícil por 2 turnos. Detalhes: +1d10 de dano por nível. Magia de Transmutação.
- **1 - Semente da Praga** — Descrição: Planta uma semente negra e podre na pele do alvo, que cresce por dentro. Efeito: Causa 1d6 de dano necrótico a 1 alvo ao toque. No turno seguinte, o alvo sofre mais 1d6 de dano necrótico. Detalhes: +1d6 de dano por nível. Magia de Encantamento.
- **2 - Corrente de Almas** — Descrição: Uma corrente feita de almas presas atravessa o peito do alvo. Efeito: Causa 2d10 de dano necrótico a 1 alvo em 10m. Se o alvo for derrotado por esta magia, você recupera 1d6 de HP. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **3 - Nuvem da Peste** — Descrição: Uma névoa verde-escura e podre se espalha pelo ar, cheirando a carne morta. Efeito: Causa 4d6 de dano necrótico em uma área de 5m. Alvos na área sofrem desvantagem em testes de Constituição por 1 turno. Exige concentração para manter a nuvem por 2 turnos. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **4 - Grito da Banshee** — Descrição: Um grito agudo e impossível de ignorar, como o de uma mulher morta há séculos. Efeito: Causa 4d6 de dano necrótico a alvos em uma área de 5m. Alvos que falharem em um teste de Sabedoria ficam com medo e têm desvantagem em testes de ataque por 1 turno. Detalhes: +1d6 de dano por nível. Magia de Encantamento.
- **5 - Sentença da Morte** — Descrição: Você aponta para o alvo e pronuncia a sentença dele em voz baixa, como um juiz dos mortos. Efeito: Causa 3d10 de dano necrótico a 1 alvo em 10m. Se o alvo estiver com menos da metade do HP, causa +2d10 de dano necrótico adicional. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **6 - Maré de Ossos** — Descrição: Uma onda de ossos e crânios surge do chão e atropela tudo no caminho. Efeito: Causa 6d10 de dano necrótico a todos os alvos em uma área de 10m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d10 de dano por nível. Magia de Invocação.
- **7 - Julgamento da Alma** — Descrição: A alma do alvo é puxada para fora do corpo por um instante e pesada diante dele. Efeito: Causa 7d10 de dano necrótico a 1 alvo em 10m. Se o alvo falhar em um teste de Constituição, fica paralisado por 1 turno. Detalhes: +1d10 de dano por nível. Magia de Adivinhação.
- **8 - Peste Eterna** — Descrição: Uma praga que não passa, espalhando manchas negras pela pele e pelo chão. Efeito: Causa 8d10 de dano necrótico em uma área de 15m. Alvos afetados sofrem 1d10 de dano necrótico por turno, por 3 turnos. Detalhes: +1d10 de dano por nível. Magia de Transmutação.
- **9 - Ferimento** — Descrição: Toca um alvo e cria uma ferida tão profunda que o corpo se recusa a devolver a vitalidade ao local. Efeito: Causa 7d10 de dano necrótico em uma um alvo ao toque. Reduz o H.P máximo total do alvo, até o mínimo de 1. Se o alvo passar em um teste de constituição recebe 1/2 do dano, mas o h.p máximo não é reduzido. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Morte Absoluta** — Descrição: Um toque final e silencioso, que apaga a chama da vida sem deixar ferida. Efeito: Causa 10d20 de dano necrótico a 1 alvo em 20m. Se o alvo for derrotado por esta magia, ele se levanta como um morto-vivo sob seu controle até o fim da Run. Detalhes: Não upa com nível. Magia de Evocação.

Nota: em relação à proposta, o usuário removeu Pó de Ossos, Dreno Sombrio, Chama Fria e Eco dos Mortos. A magia de nv 9, proposta como Eclipse da Morte (9d10 em área de 30m), foi reescrita e renomeada para Ferimento (7d10 ao toque, com redução de HP máximo) — correção final enviada em 05/12/2026.

### 🌊 Aquático (17) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as principais magias de água, independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Não existe dano aquático: o dano de magias de água é cortante, contundente ou perfurante.

- **1 - Lâmina d'Água** — Descrição: A água se condensa na sua mão em uma lâmina fina e afiada como vidro. Efeito: Causa 1d8 de dano cortante a 1 alvo em 10m. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **1 - Pulmão d'Água** — Descrição: Uma bolha de ar se forma dentro do peito do alvo, e a água ao redor passa a ser respirável como ar. Efeito: 1 alvo em 10m pode respirar debaixo d'água por 3 turnos e ganha vantagem em testes de Fôlego enquanto durar o efeito. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Poça Escorregadia** — Descrição: Uma poça se espalha pelo chão e deixa o piso liso como sabão. Efeito: Cria uma poça em uma área de 3m que conta como terreno difícil por 2 turnos. Alvos que entrarem na área precisam passar em um teste de Destreza ou caem no chão. Ao levantarem perdem 50% de seu deslocamento. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Sentido das Correntes** — Descrição: Você fecha os olhos e sente a água ao redor como se fosse parte do seu corpo. Efeito: Você descobre a posição de criaturas e objetos em contato com a água em um raio de 10m, mesmo que estejam escondidos ou submersos. Ganha Vantagem em testes de percepção e natureza por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Espelho d'Água** — Descrição: A superfície da água ao seu redor fica lisa como um espelho e reflete uma cópia sua que não está lá. Efeito: Cria um reflexo ilusório seu sobre uma superfície de água em até 10m. Alvos que falharem em um teste de Percepção atacam o reflexo em vez de você. O reflexo dura 3 turnos. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Ilusão.
- **2 - Laço d'Água** — Descrição: Um jato de água se enrola no alvo como uma corda viva e o puxa para você. Efeito: Causa 2d8 de dano cortante a 1 alvo em 10m e o puxa 3m na sua direção. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **2 - Encharcar** — Descrição: A roupa e a pele do alvo ficam pesadas de água, pingando sem parar, como se ele tivesse caído num rio. Efeito: 1 alvo em 10m fica encharcado por 2 turnos. Enquanto estiver encharcado, possui fraqueza a dano elétrico/gelo e resistência a dano de fogo, e ele tem desvantagem em testes para resistir a magias elétricas/frias. Detalhes: Não upa com nível. Magia de Transmutação.
- **3 - Redemoinho** — Descrição: A água gira cada vez mais rápido até virar um funil que engole tudo no meio. Efeito: Causa 4d6 de dano contundente a alvos em uma área de 5m e os puxa para o centro da área. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são puxados. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **4 - Muralha d'Água** — Descrição: Uma parede de água se ergue do chão e fica parada no ar, densa como pedra. Efeito: Cria uma muralha de água com 10m de largura e 3m de altura em até 10m. Ela bloqueia a visão e ataques à distância por 2 turnos. Quem tentar atravessá-la sofre 2d6 de dano contundente. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Abjuração.
- **4 - Água Gélida** — Descrição: A água ao redor do alvo fica gelada de repente, fria como o fundo de um lago no inverno. Efeito: Causa 4d6 de dano contundente a alvos em uma área de 5m e aplica 1 nível de congelamento neles. Cada nível de congelamento diminui em 1m o deslocamento do alvo, até que ele fique próximo de uma fonte de calor e não esteja em contato com gelo. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Chuva de Agulhas** — Descrição: Gotas de água caem do céu finas e rápidas como agulhas de costura. Efeito: Causa 10d6 de dano perfurante a alvos em uma área de 10m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Fonte da Vida** — Descrição: Água limpa brota das suas mãos e lava o corpo do alvo, levando embora o veneno e o calor da ferida. Efeito: 1 alvo ao toque recupera 2d6 de HP, remove a condição envenenado e perde 2 níveis de calor. Detalhes: +1d6 de cura por nível. Magia de Evocação.
- **6 - Onda Esmagadora** — Descrição: Uma onda do tamanho de uma casa se forma do nada e desaba sobre tudo. Efeito: Causa 6d10 de dano contundente a todos os alvos em uma área de 15m e os empurra 5m para trás. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são empurrados. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **7 - Afogamento** — Descrição: A água entra pela boca e pelo nariz do alvo e enche os pulmões dele, mesmo ele estando em terra seca. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, sofre 7d6 de dano contundente e começa a sufocar por 2 turnos, seguindo a regra de Dano de Sufocamento (teste todo turno para manter o ar; se falhar, o HP zera). Se passar no teste, sofre 1/2 do dano e não sufoca. Exige concentração para ser mantida. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **8 - Abismo d'Água** — Descrição: O chão se abre em um poço fundo de água escura que puxa tudo para baixo. Efeito: Causa 8d10 de dano contundente a alvos em uma área de 15m. Alvos que falharem em um teste de Força ficam presos no fundo do poço por 1 turno. Detalhes: +1d10 de dano por nível. Magia de Transmutação.
- **9 - Pressão do Abismo** — Descrição: O peso de um oceano inteiro desce sobre a área de uma vez, como se o fundo do mar tivesse subido para esmagar tudo. Efeito: Causa 9d10 de dano contundente a alvos em uma área de 15m. Alvos que falharem em um teste de Energia perdem 75% do deslocamento e têm desvantagem em todos os testes físicos por 2 turnos, como na regra de Tempestade e Hipotermia. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Dilúvio** — Descrição: O céu se abre e uma quantidade impossível de água cai de uma vez, como se o mar tivesse virado de cabeça para baixo. Efeito: Causa 10d20 de dano contundente a alvos em uma área de 30m. Alvos que falharem em um teste de Destreza são arrastados 10m para longe de você. Detalhes: Não upa com nível. Magia de Evocação.

Nota: versão final do usuário (05/12/2026) com ajustes em relação à proposta v2: Poça Escorregadia — ao levantar, perde 50% do deslocamento; Sentido das Correntes — ganha Vantagem em testes de percepção e natureza por 2 turnos; Encharcar — fraqueza a elétrico/gelo e resistência a fogo, com desvantagem em testes contra magias elétricas/frias (em vez de +1d6 de dano elétrico); Chuva de Agulhas — dano alterado de 5d6 para 10d6.


### ⛰️ Terrestre (16) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as principais magias de terra, independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Não existe dano terrestre: o dano de magias de terra é cortante, contundente ou perfurante.

- **1 - Punho de Pedra** — Descrição: Sua mão fica coberta de pedra áspera e pesada como um martelo. Efeito: Causa 1d8 de dano contundente a 1 alvo ao toque. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **1 - Sentido Sísmico** — Descrição: Você encosta a mão no chão e sente cada passo e cada vibração como se o solo fosse sua pele. Efeito: Você descobre a posição de criaturas em contato com o chão em um raio de 10m, mesmo que estejam escondidas ou subterrâneas. Ganha Vantagem em testes de percepção e natureza por 2 turnos enquanto estiver em contato com o solo. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Pele de Rocha** — Descrição: Uma camada fina de pedra cobre sua pele como uma casca. Efeito: Você ganha +2 de P.D e resistência a dano contundente por 2 turnos. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Toca Rápida** — Descrição: O solo à sua frente amolece e se abre como se fosse água, só para você passar. Efeito: 1 alvo em 10m ganha deslocamento de escavação igual à metade do seu deslocamento por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Areia Movediça** — Descrição: O chão sob os pés do alvo vira areia solta que puxa para baixo. Efeito: Cria uma área de areia movediça de 3m que conta como terreno difícil por 2 turnos. Alvos que entrarem na área precisam passar em um teste de Força ou ficam presos, afundados até o joelho sem se mover, por 1 turno. Detalhes: Não upa com nível. Magia de Transmutação.
- **2 - Estacas de Pedra** — Descrição: Estacas afiadas de pedra brotam do chão de uma vez, como dentes. Efeito: Causa 2d8 de dano perfurante a 1 alvo em 10m. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **2 - Peso da Terra** — Descrição: O ar ao redor do alvo fica pesado e o chão parece puxar os pés dele para baixo. Efeito: 1 alvo em 10m faz um teste de Força. Se falhar, seu deslocamento é reduzido em 50% por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **3 - Tremor** — Descrição: O chão treme sob os pés de todos, como se algo enorme tivesse pisado do outro lado da sala. Efeito: Causa 4d6 de dano contundente a alvos em uma área de 5m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não caem no chão. Alvos que falharem caem no chão e perdem 50% do deslocamento ao levantarem. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **4 - Muralha de Pedra** — Descrição: Uma parede de pedra maciça se ergue do chão e fica parada, sólida como uma montanha em miniatura. Efeito: Cria uma muralha de pedra com 20m de largura e 2m de altura em até 10m. Ela bloqueia a visão e a passagem por 3 turnos. Não pode ser atravessada, só contornada ou quebrada. Requer concentração para se manter. Detalhes: Não upa com nível. Magia de Invocação.
- **4 - Fissura** — Descrição: O chão se abre em uma fenda escura que corre em linha reta, engolindo o que estiver no caminho. Efeito: Abre uma fenda em linha reta de 10m a partir de você. Alvos na linha fazem um teste de Destreza. Se falharem, caem na fenda, sofrem 4d6 de dano contundente e ficam presos por 1 turno. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Chuva de Pedras** — Descrição: Pedras caem do céu como granizo, pesadas e sem avisar. Efeito: Causa 5d6 de dano contundente a alvos em uma área de 10m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Tempestade de Areia** — Descrição: Uma nuvem de areia e poeira se levanta e engole a área, riscando a pele e cegando quem estiver dentro. Efeito: Cria uma tempestade de areia em uma área de 10m por 2 turnos. Alvos dentro da área têm desvantagem em testes de ataque e de Percepção. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Evocação.
- **6 - Terremoto** — Descrição: O chão inteiro se levanta e racha, como se a terra estivesse se virando do avesso. Efeito: Causa 6d10 de dano contundente a todos os alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não caem no chão. Alvos que falharem caem no chão. O chão rachado conta como terreno difícil por 2 turnos. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **7 - Soterramento** — Descrição: A terra se abre sob o alvo e se fecha por cima dele, como uma cova que se cava sozinha. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, sofre 7d6 de dano contundente e começa a sufocar por 2 turnos, seguindo a regra de Dano de Sufocamento (teste todo turno para manter o ar; se falhar, o HP zera). Se passar no teste, sofre 1/2 do dano e não sufoca. Exige concentração para ser mantida. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **8 - Deslizamento** — Descrição: Uma encosta inteira de pedra e terra se solta e desce como uma avalanche, levando tudo no caminho. Efeito: Causa 8d10 de dano contundente a alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Alvos que falharem são arrastados 10m e ficam soterrados por 1 turno, seguindo a regra de Dano de Sufocamento. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Colapso da Montanha** — Descrição: Uma montanha inteira desaba de uma vez, e o chão some sob os pés de todos. Efeito: Causa 10d20 de dano contundente a alvos em uma área de 30m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Alvos que falharem ficam soterrados por 1 turno, seguindo a regra de Dano de Sufocamento. Detalhes: Não upa com nível. Magia de Evocação.

Nota: versão final do usuário (05/12/2026) com ajustes em relação à proposta: Pele de Rocha +2 de P.D (era +1); Areia Movediça — preso afundado até o joelho sem se mover; Peso da Terra — sem a referência à Sobrecarga; Tremor — ao levantar perde 50% do deslocamento; Muralha de Pedra — 20m de largura × 2m de altura (era 10m × 3m) e requer concentração; Deslizamento — arrasta 10m (era 5m). Nível 9 ficou vazio de propósito.


### 💨 Vento (16) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as principais magias de vento, independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Não existe dano de vento: o dano é físico variado (cortante, contundente ou perfurante); som é só uma minoria das magias.

- **1 - Lâmina de Vento** — Descrição: O ar se afia na sua mão até virar uma lâmina invisível que corta tudo na linha. Efeito: Causa 1d8 de dano cortante a alvos em uma linha reta de 10m a partir de você. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **1 - Corrente Ascendente** — Descrição: Uma coluna de ar quente sobe do chão e levanta o alvo como se ele não pesasse nada. Efeito: 1 alvo em 10m sobe 5m no ar e fica suspenso por 1 turno. No turno seguinte ele cai dessa altura, ou pode ser movido pelo vento. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Sussurro do Vento** — Descrição: Sua voz pega carona no vento e chega longe, baixa demais para quem não é o alvo ouvir. Efeito: Você envia uma mensagem curta a 1 alvo em até 30m, ou ouve sons em até 20m. Ganha Vantagem em testes de Percepção auditiva por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Desvio de Vento** — Descrição: Uma rajada atravessa na frente do projétil e o tira do caminho no último instante. Efeito: Usa sua reação para desviar 1 ataque à distância contra você ou 1 aliado em 5m. O ataque erra se você tirar um resultado maior no teste de ataque que o dele. Detalhes: Não upa com nível. Magia de Abjuração.
- **2 - Asas de Vento** — Descrição: O ar se enrola nas suas costas e te segura no céu como se você tivesse asas. Efeito: 1 alvo em 10m ganha deslocamento aéreo igual ao seu deslocamento terrestre por 3 turnos. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Transmutação.
- **2 - Rajada Cortante** — Descrição: Um cone de ar afiado corta como uma fileira de lâminas e empurra quem estiver no caminho. Efeito: Causa 2d8 de dano cortante a alvos em um cone de 5m e os empurra 3m para trás. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são empurrados. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **3 - Tornado** — Descrição: Um funil de vento se forma do nada, gira cada vez mais rápido e levanta tudo no meio. Efeito: Causa 4d6 de dano perfurante a alvos em uma área de 5m e os levanta 5m no ar. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são levantados. Quem for levantado cai no turno seguinte e sofre o Dano de Queda (1d10). Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **3 - Sopro Dispersor** — Descrição: Um sopro forte atravessa a área e leva embora tudo o que está suspenso no ar. Efeito: Dispersa nuvens, névoas e gases em uma área de 10m, encerrando seus efeitos na área, e apaga chamas não mágicas. Não causa dano. Detalhes: Não upa com nível. Magia de Transmutação.
- **4 - Ciclone Protetor** — Descrição: Um redemoinho gira ao seu redor e empurra para longe tudo o que tenta se aproximar. Efeito: Por 2 turnos, ataques à distância contra você têm desvantagem, e alvos que entrarem em 3m de você são empurrados 3m para trás. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Abjuração.
- **4 - Bolha de Silêncio** — Descrição: O ar dentro da área fica parado e nenhum som sai nem entra nela. Efeito: Cria uma área de 5m em silêncio por 2 turnos. Ninguém dentro pode ser ouvido de fora. Detalhes: Não upa com nível. Magia de Ilusão.
- **5 - Vendaval** — Descrição: Uma parede de vento desce em linha reta e arrasta tudo no caminho. Efeito: Causa 5d6 de dano contundente a alvos em uma linha reta de 15m e os empurra 5m para trás. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são empurrados. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Corrente de Ar** — Descrição: Uma corrente de ar forte se forma no ar e carrega quem estiver nela como um rio carrega um barco. Efeito: Cria uma corrente de 10m em uma direção por 3 turnos. Alvos dentro dela são movidos 5m por turno na direção da corrente, sem gastar deslocamento. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Transmutação.
- **6 - Furacão** — Descrição: Um furacão se forma sobre a área e levanta tudo, girando, antes de jogar no chão. Efeito: Causa 6d10 de dano contundente a alvos em uma área de 15m e os levanta 10m no ar. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são levantados. Quem for levantado cai no turno seguinte e sofre o Dano de Queda. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **7 - Grito do Vento** — Descrição: Um grito agudo rasga o ar e deixa os ouvidos zumbindo, sem que ninguém consiga ouvir mais nada. Efeito: Causa 7d6 de dano cortante a alvos em uma área de 10m. Alvos que falharem em um teste de Constituição ficam surdos por 2 turnos e têm desvantagem em testes de Percepção. Alvos que passarem recebem 1/2 do dano e não ficam surdos. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **8 - Olho do Furacão** — Descrição: Uma tempestade se forma ao seu redor, mas no centro dela o ar fica parado e calmo, como se nada estivesse acontecendo. Efeito: Causa 8d10 de dano contundente a alvos em uma área de 15m. Você e aliados em um centro calmo de 5m não sofrem dano. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Fúria do Céu** — Descrição: O céu inteiro desaba em vento, levantando tudo no caminho como se o mundo tivesse virado de cabeça para baixo. Efeito: Causa 20d10 de dano contundente a alvos em uma área de 10m e os levanta 50m no ar. Alvos que passarem em um teste de Destreza recebem 1/2 do dano e não são levantados. Quem for levantado cai no turno seguinte e sofre o Dano de Queda. Detalhes: Não upa com nível. Magia de Evocação.

Nota: versão final do usuário (05/12/2026) com ajustes em relação à proposta: Corrente Ascendente — no turno seguinte o alvo cai dessa altura (antes descia devagar, sem Dano de Queda); Desvio de Vento — o ataque só erra se o usuário tirar resultado maior no teste de ataque que o atacante (antes errava automaticamente); Bolha de Silêncio — sem a frase sobre testes de Percepção auditiva falharem dentro da área; Furacão — Dano de Queda sem o valor (2d10) entre parênteses; Fúria do Céu — 20d10 em área de 10m e levanta 50m (era 10d20 em área de 30m, levantando 10m). Nível 9 ficou vazio de propósito.


### 🌱 Planta (16) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as principais magias de planta, independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Não existe dano de planta: o dano é físico variado (cortante, contundente ou perfurante).

- **1 - Broto Espinhoso** — Descrição: Um espinho grosso brota da sua mão e voa como uma flecha. Efeito: Causa 1d8 de dano perfurante a 1 alvo em 10m. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **1 - Raízes Agarradas** — Descrição: Raízes finas se espalham sob o chão e ficam quietas, esperando alguém pisar. Efeito: Cria uma armadilha de raízes em uma área de 3m que fica oculta até o fim da Run ou até disparar. A primeira criatura que entrar na área precisa passar em um teste de Destreza ou fica enraizada: não pode se deslocar, mas ainda pode atacar e agir. A vítima pode tentar se soltar com um teste de Força 1× por turno. Alvos que passarem em um teste de Percepção notam as raízes antes de pisar nelas. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Manto de Folhas** — Descrição: Folhas e ramos crescem sobre o corpo do alvo e o cobrem como uma capa da floresta. Efeito: 1 alvo em 10m ganha Vantagem em testes de Furtividade por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Fruto da Clareira** — Descrição: Uma fruta redonda e cheirosa cresce na sua mão, madura na hora. Efeito: Cria 1 fruto. Quem comer o fruto recupera 1d6 de HP. O fruto dura até o fim da Run. Detalhes: +1 fruto por nível. Magia de Evocação.
- **2 - Raiz Profunda** — Descrição: Raízes grossas saem dos pés do alvo e o prendem ao chão como uma árvore. Efeito: 1 alvo em 10m não pode ser movido à força, empurrado, puxado nem levantado por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **2 - Memória das Raízes** — Descrição: Você encosta a mão no chão e as raízes contam o que passou por ali. Efeito: Você descobre quantas criaturas passaram por uma área de 10m nesta Run e há quantos turnos, e ganha Vantagem em testes de Sobrevivência para rastreá-las por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **3 - Cipó Estrangulador** — Descrição: Um cipó grosso salta do chão e se enrola no alvo como uma serpente. Efeito: Causa 4d6 de dano perfurante a 1 alvo em 10m. Se o alvo falhar em um teste de Força, fica preso pelo cipó até passar em um teste de Força, podendo tentar se soltar 1× por turno. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **3 - Vinhas Famintas** — Descrição: Vinhas com espinhos se espalham pelo chão e se mexem sozinhas, procurando pernas para morder. Efeito: Cria uma área de vinhas de 5m por 2 turnos. Com 1 ação, você faz as vinhas atacarem: causam 2d6 de dano perfurante a alvos na área. Exige concentração para ser mantida. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **4 - Dríade** — Descrição: Uma mulher feita de galhos e folhas se ergue do chão e olha para você esperando ordens. Efeito: Invoca 1 Dríade por 3 turnos. Exige concentração para ser mantida. A Dríade age gastando 1 das suas ações por turno, tem deslocamento igual ao seu e é destruída por qualquer golpe. Em sua ação ela pode atacar com galhos, causando 1d6 de dano perfurante a 1 alvo em 10m, ou esconder 1 aliado em folhagem: o aliado ganha Vantagem em testes de Furtividade até o próximo turno. Detalhes: Não upa com nível. Magia de Invocação.
- **4 - Pólen do Sono** — Descrição: Uma nuvem de pólen dourado sai da sua mão e flutua até o alvo como poeira ao sol. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, dorme por 1 turno e acorda se sofrer dano. Detalhes: Não upa com nível. Magia de Encantamento.
- **5 - Chuva de Espinhos** — Descrição: Espinhos caem do céu como granizo e ficam cravados no chão, apontando para cima. Efeito: Causa 5d6 de dano perfurante a alvos em uma área de 10m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Os espinhos ficam no chão por 2 turnos: quem se deslocar dentro da área sofre 1d4 de dano perfurante por metro. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Vinha Ponte** — Descrição: Vinhas grossas se entrelaçam e formam uma ponte ou uma escada onde não havia nada. Efeito: Cria uma ponte ou escada de vinhas de 10m por 3 turnos. Aliados podem atravessar vãos e subir usando seu deslocamento. Detalhes: +2 Metros por nível. Magia de Invocação.
- **6 - Bosque de Espinhos** — Descrição: O chão inteiro brota espinhos de uma vez, como se a floresta tivesse acordado brava. Efeito: Causa 6d10 de dano perfurante a alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Alvos que falharem ficam presos pelos espinhos por 1 turno. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **7 - Prisão de Vinhas** — Descrição: Vinhas grossas como cordas saem do chão por todos os lados e agarram tudo o que estiver na área. Efeito: Causa 7d6 de dano perfurante a alvos em uma área de 10m. Alvos que falharem em um teste de Força ficam presos por 2 turnos, podendo tentar se soltar com um teste de Força 1× por turno. Alvos que passarem recebem 1/2 do dano e não ficam presos. Alvos que falharem recebem 1d4 de dano perfurante. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **8 - Ent** — Descrição: Uma árvore imensa se levanta do chão, abre dois olhos de madeira e dá um passo na sua direção. Efeito: Invoca 1 Ent por 3 turnos. Exige concentração para ser mantida. O Ent age gastando 1 das suas ações por turno, tem deslocamento igual à metade do seu e ataca com um galho, causando 2d20 de dano contundente corpo a corpo. O corpo do Ent ocupa 3m e bloqueia a passagem: criaturas precisam passar em um teste de Potência Física para atravessar o espaço dele. O Ent é destruído ao sofrer 100 de dano acumulado. Detalhes: +1d20 de dano por nível. Magia de Invocação.
- **10 - Despertar da Floresta** — Descrição: A floresta inteira acorda de uma vez: árvores se levantam, espinhos brotam do chão e o mato fecha o caminho. Efeito: Causa 10d10 de dano perfurante a alvos em uma área de 30m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. A área vira floresta até o fim da Run: conta como terreno difícil para inimigos e quem se deslocar dentro dela sofre 1d4 de dano perfurante por metro. Detalhes: Não upa com nível. Magia de Evocação.

Nota: versão final do usuário (05/12/2026) com ajustes em relação à proposta: Vinha Ponte — +2 metros por nível e tipo alterado para Invocação (antes não upava, Transmutação); Prisão de Vinhas — alvos que falharem recebem 1d4 de dano perfurante adicional; Ent — ataque 2d20 (era 2d10), +1d20 por nível (era +1d10) e destruído com 100 de dano acumulado (era 20); Despertar da Floresta — dano 10d10 (era 10d20). Nível 9 ficou vazio de propósito.


### 💥 Energia (13) — DEFINITIVO (versão final enviada pelo usuário em 05/12/2026)
Listadas as principais magias de energia, independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Dano de energia existe no sistema e é o dano principal desta categoria. O efeito de desintegrar / destruir moléculas e impedir retorno à vida é exclusivo da Desintegração (nv 10).

- **1 - Dardo de Energia** — Descrição: Uma ponta de energia pura se forma na sua mão e voa como um dardo, sem peso e sem som. Efeito: Causa 1d8 de dano de energia a 1 alvo em 10m. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **1 - Carga Viva** — Descrição: A arma do alvo começa a brilhar por dentro, carregada de energia que vibra na lâmina. Efeito: 1 arma em até 10m fica carregada de energia por 2 turnos. Ataques com ela causam +1d6 de dano de energia. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **1 - Sentido de Mana** — Descrição: Você fecha os olhos e o mundo vira um mapa de luzes: cada fonte de mana brilha como uma fogueira no escuro. Efeito: Você descobre criaturas com P.M., itens mágicos e magias ativas em um raio de 10m, mesmo que estejam escondidos. Ganha Vantagem em testes de Arcanismo por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Ruído de Mana** — Descrição: Um zumbido de energia envolve o alvo e embaralha a mana dele, como estática no ouvido. Efeito: 1 alvo em 10m fica com a mana embaralhada por 2 turnos. A próxima magia que ele conjurar custa +1 P.M de nível 1. Detalhes: Não upa com nível. Magia de Abjuração.
- **2 - Salto de Energia** — Descrição: Seu corpo se dissolve em energia pura e se refaz em outro lugar, no mesmo instante. Efeito: Você reaparece em um ponto em até 10m, sem gastar deslocamento. Detalhes: Não upa com nível. Magia de Invocação.
- **3 - Dreno de Mana** — Descrição: Um fio de energia sai da sua mão e puxa a mana do alvo para você, como sugar por um canudo. Efeito: Causa 4d6 de dano de energia a 1 alvo em 10m. Se o alvo falhar em um teste de Constituição, perde 1 P.M. de nível 1, se tiver. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **4 - Barreira de Energia** — Descrição: Uma parede de energia pura se ergue no ar, transparente como vidro e firme como pedra — só para magia. Efeito: Cria uma barreira de energia com 5m de largura e 3m de altura em até 10m, por 2 turnos. Magias e truques que tentarem atravessá-la são dissipados. A barreira não bloqueia passagem física nem ataques com armas. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Abjuração.
- **5 - Nova de Energia** — Descrição: Uma esfera de energia pura explode do seu peito para todos os lados, como uma estrela nascendo. Efeito: Causa 5d6 de dano de energia a alvos em uma área de 10m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **6 - Onda de Energia** — Descrição: Uma onda de energia pura varre a área e deixa o ar vibrando, como depois de um trovão. Efeito: Causa 6d10 de dano de energia a alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Alvos que falharem em um teste de Constituição não podem usar reações por 1 turno. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **7 - Reflexo de Energia** — Descrição: Uma película de energia cobre seu corpo e brilha como um espelho, esperando a próxima magia chegar. Efeito: Por 2 turnos, a primeira magia de dano que acertar você é refletida: o conjurador dela sofre 1/2 do dano da magia. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Abjuração.
- **8 - Erupção de Energia** — Descrição: A energia acumulada no ar explode de uma vez, como uma represa que se rompe. Efeito: Causa 8d10 de dano de energia a alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Alvos que falharem em um teste de Constituição têm desvantagem em testes de ataque por 1 turno. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **9 - Supernova** — Descrição: Você junta toda a energia que consegue segurar e solta de uma vez, brilhando como um sol pequeno — e o esforço queima você junto. Efeito: Causa 10d10 de dano de energia a alvos em uma área de 15m. Alvos que passarem em um teste de Destreza recebem 1/2 do dano. Você sofre 2d10 de dano de energia pelo esforço. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Desintegração** — Descrição: Convoca uma quantidade imensa de energia que destrói as moléculas e a matéria. Efeito: Causa 40d10 de dano de energia em 1 alvo em 5m. Caso o alvo chegue a 0 de H.P por isso seu corpo é desintegrado, e não pode mais voltar a vida. Só pode ser usada 1× por Run. Detalhes: Não upa com nível. Magia de Evocação.

Nota: versão final do usuário (05/12/2026) com ajustes em relação à proposta: Ruído de Mana — a próxima magia custa +1 P.M de nível 1 (antes +1 P.M. do nível da magia); Supernova — dano 10d10 (era 9d10).

### 🛡️ Abjuração (18) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026)
Listadas aqui as principais magias de abjuração. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Todas as magias desta categoria são de Abjuração; a maioria não dá dano direto — o foco é proteção, selo, dissipação e defesa contra magia. Níveis 7 e 9 vazios.

- **1 - Selo de Repulsão** — Descrição: Um selo brilha no objeto e espera quieto, como uma porta que empurra de volta quem tenta abrir. Efeito: Sela 1 objeto de até 1m por 2 turnos. A primeira criatura que não seja você a tocar o objeto é empurrada 3m para trás, e o selo se desfaz. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Manto Elemental** — Descrição: Uma camada fina e invisível cobre seu corpo e muda de cor conforme o perigo que ela vai segurar. Efeito: Escolha 1 tipo de dano: fogo, gelo, elétrico, ácido, veneno, radiante, necrótico, energia ou psíquico. Você ganha resistência a esse tipo de dano no próximo turno. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Mente Blindada** — Descrição: Uma parede sem som se ergue dentro da sua cabeça e nada de fora consegue entrar nela. Efeito: Você fica imune a medo e paralisia por 2 turnos. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Santuário** — Descrição: Uma luz suave envolve você e os olhos dos inimigos escorregam para outro lugar, sem encontrar onde mirar. Efeito: Por 2 turnos, inimigos precisam passar em um teste de Sabedoria para atacar você ou conjurar magias contra você. O efeito termina se você atacar ou conjurar uma magia ofensiva. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Selo de Porta** — Descrição: Uma runa se grava na porta e tranca tudo por dentro, como se a madeira tivesse virado pedra. Efeito: Sela 1 porta, baú ou passagem de até 3m até o fim da Run. Só você pode abrir, ou quem dissipar o selo com uma magia de dissipação. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Círculo de Proteção** — Descrição: Um círculo de luz se abre no chão aos seus pés e cobre quem estiver dentro dele. Efeito: Aliados em uma área de 5m ao seu redor ganham +1 de P.D. por 2 turnos. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Abjuração.
- **3 - Quebra de Concentração** — Descrição: Um estalo seco corta o ar e a magia do outro se desfaz no meio do caminho, como uma corda arrebentada. Efeito: 1 conjurador em 10m faz um teste de Constituição. Se falhar, perde a concentração imediatamente. Detalhes: Não upa com nível. Magia de Abjuração.
- **1 - Armadura arcana** — Descrição: Uma casca fina e transparente cobre seu corpo e brilha uma vez, esperando o golpe que vai segurar. Efeito: Conjure essa magia sem usar nenhuma armadura e sua P.D base passa a ser 13 + M.Destestreza. Não soma com outros efeitos desse tipo. Detalhes: Não upa com nível. Magia de Abjuração. Ritual.
- **4 - Contra Magia** — Descrição: Você enreda a conjuração de uma magia impedindo que o conjurador a conclua. Efeito: Usa sua reação para barrar uma Conjuração que possa ouvir. Detalhes: Não upa com nível. Magia de Abjuração.
- **2 - Escudo** — Descrição: Uma barreira de energia te envolve no momento do ataque barrando o mesmo. Efeito: Usa sua reação para conjurar o escudo e sua P.D aumenta em 5 por 1 turno. Não pode ser conjurado duas vezes seguidas. Detalhes: Não upa com nível. Magia de Abjuração.
- **6 - Esfera Invulnerável** — Descrição: Cria uma esfera de energia inviolável. Efeito: Cria uma esfera em 3m de raio que proíbe qualquer magia de nível inferior de afetar quem está dentro. Detalhes: Aumenta o nível de proteção. Magia de Abjuração.
- **5 - Último Selo** — Descrição: Um selo dourado se grava no peito do alvo e segura a vida dele por um fio, só até o último instante. Efeito: 1 aliado em 10m fica marcado por 2 turnos. Se ele cairia a 0 de HP nesse tempo, ele fica com 1 de HP, uma vez, e o selo se quebra. Detalhes: Não upa com nível. Magia de Abjuração.
- **6 - Banimento** — Descrição: Uma palavra seca ecoa e as criaturas chamadas de outro lugar se desfazem no ar, como fumaça soprada. Efeito: Criaturas invocadas em uma área de 10m fazem um teste de Constituição. Quem falhar é dissipado e volta para a sua origem. Detalhes: Não upa com nível. Magia de Abjuração.
- **6 - Proteção contra morte** — Descrição: Faz com que um alvo a beira da morte fique por tempo indeterminado nesse estado sem morrer. Efeito: O usuário pode escolher um alvo em 20m para aplicar essa benção, quando aliado com a benção chegar a 0 de H.P ele ficará desmaiado no chão sem morrer, independente de tentarem o finalizar ou não. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Abjuração.
- **8 - Campo de Anti Magia** — Descrição: O ar dentro da área fica pesado e parado, e nenhuma magia consegue nascer ali dentro. Efeito: Cria um raio de 5m ao seu redor por 2 turnos. Nenhuma magia ou truque pode ser conjurado dentro da área, nem por você nem por seus aliados. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Abjuração.
- **8 - Resiliência Primordial** — Descrição: Concede resistência aos elementos principais. Efeito: Ao conjurar você ganha resistência a fogo, gelo, elétrico, ácido e veneno. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Abjuração.
- **8 - Limpar Mente** — Descrição: A mente se torna blindada e protegida. Efeito: Por 2 turnos, uma criatura voluntária que você tocar fica imune a dano psíquico, a qualquer efeito que poderia sentir suas emoções ou ler seus pensamentos, a magias de adivinhação e à condição enfeitiçado. Detalhes: Não upa com nível. Magia de Abjuração.
- **10 - Muralha Prismática** — Descrição: Cria uma muralha prismática com 7 cores que o protegem e aplicam efeitos a invasores. Efeito: Por 3 turnos a muralha se ergue em 10m. Tudo dentro dessa muralha inicialmente pode sair, ao menos que você diga que não. Quem tentar atravessar a parede terá de colidir com as 7 camadas da barreira, cada camada causa nessa sequência: 6d10 de dano de fogo » gelo » elétrico » veneno » ácido » psíquico » energia. Detalhes: Não upa com nível. Magia de Abjuração.

Nota: versão final do usuário (06/12/2026) com ajustes em relação à proposta: Santuário, Selo de Porta e Círculo de Proteção passaram para o nível 1; Manto Elemental — resistência só no próximo turno (era 2 turnos); Casca de Mana foi substituída por Armadura arcana (nv 1, Ritual, P.D base 13 + modificador de Destreza); Desfazer Magia, Selo Arcano, Muralha de Runas e Dissolução Total saíram; entraram Contra Magia (nv 4), Escudo (nv 2), Esfera Invulnerável (nv 6), Proteção contra morte (nv 6), Resiliência Primordial (nv 8), Limpar Mente (nv 8) e Muralha Prismática (nv 10); Campo de Negação foi renomeado para Campo de Anti Magia.

---

### 🧠 Psíquico (5) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026)
Listadas aqui as principais magias psíquicas. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Decisão do usuário em 06/12/2026: Psíquico fica SÓ com magias de dano psíquico; os outros efeitos mentais (ler a mente, controlar, apagar memória, telepatia, esconder a mente) vão se encaixar nas outras categorias (Adivinhação, Encantamento, Ilusão etc.). Níveis 2, 4, 7, 8 e 9 vazios de propósito.

- **1 - Choque Mental** — Descrição: Um estalo seco dentro da cabeça do alvo, como um tapa que ninguém viu dar. Efeito: Causa 1d8 de dano psíquico a 1 alvo em 10m. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **3 - Explosão Psíquica** — Descrição: Um grito que só existe dentro da cabeça estoura no meio do grupo, e todo mundo sente a mente tremer. Efeito: Causa 3d6 de dano psíquico a alvos em uma área de 5m. Detalhes: +1d6 de dano por nível. Magia de Evocação.
- **5 - Tempestade de Pensamentos** — Descrição: Mil vozes gritam ao mesmo tempo dentro da cabeça dos alvos, e nenhum pensamento consegue ficar inteiro. Efeito: Causa 5d8 de dano psíquico a alvos em uma área de 5m. Alvos que falharem em um teste de Sabedoria têm desvantagem em testes de ataque por 1 turno. Exige concentração para ser mantido. Detalhes: +1d8 de dano por nível. Magia de Evocação.
- **6 - Grito Silencioso** — Descrição: Um grito sem som atravessa a mente de todos ao redor, e só quem está dentro da cabeça sente o impacto. Efeito: Alvos em uma área de 10m ao seu redor fazem um teste de Sabedoria. Quem falhar sofre 6d10 de dano psíquico, quem passar sofre metade. Detalhes: +1d10 de dano por nível. Magia de Evocação.
- **10 - Devorar Mente** — Descrição: Sua mente morde a dele e arranca um pedaço, deixando um vazio onde antes tinha pensamento. Efeito: Causa 10d10 de dano psíquico a 1 alvo em 10m. Se o alvo falhar em um teste de Sabedoria, ele não pode conjurar magias nem truques por 2 turnos. Detalhes: Não upa com nível. Magia de Evocação.

---

### 👁️ Ilusão (17) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026)
Listadas aqui as principais magias de ilusão. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Níveis 7 e 9 vazios.

- **1 - Disfarce Ilusório** — Descrição: Seu rosto se derrete como cera e volta em outro formato, com outra voz e outras roupas, sem você tocar em nada. Efeito: Você muda sua aparência, mantendo sua categoria de tamanho. Quem interagir com você faz um teste de Manipulação; quem falhar acredita no disfarce. Detalhes: Não upa com nível. Magia de Ilusão. Ritual.
- **1 - Voz Falsa** — Descrição: Sua boca se move, mas a voz que sai não é a sua — é a de alguém que você já ouviu, vinda do lugar que você apontar. Efeito: Você fala com a voz de 1 criatura que já ouviu, ou cria um som simples (passos, uma porta, um grito curto) em até 10m, por 2 turnos. Quem ouvir faz um teste de Percepção; quem falhar acredita no som. Detalhes: Não upa com nível. Magia de Ilusão.
- **1 - Falso Tesouro** — Descrição: Um pedaço de ferro velho brilha de repente como ouro novo, e até o peso dele parece o de uma joia. Efeito: 1 objeto de até 1m parece ser feito de ouro ou pedra preciosa. Quem tocar ou examinar o objeto faz um teste de Manipulação; quem falhar acredita que ele é valioso. Detalhes: Não upa com nível. Magia de Ilusão. Ritual.
- **1 - Escrita Ilusória** — Descrição: Você escreve em um pergaminho, papel ou qualquer outro material adequado e tinge ele com uma poderosa ilusão. Efeito: Para você e para qualquer criatura que você designar quando você conjura essa magia, a escrita parece normal, escrita com a sua caligrafia e transmite qualquer que seja a mensagem que você desejava quando escreveu o texto. Para todos os outros, a escrita aparece como se tivesse sido escrita com uma caligrafia desconhecida ou mágica que é inteligível. Alternativamente, você pode fazer a escrita parecer uma mensagem totalmente diferente, escrita com uma caligrafia e idioma diferentes, apesar de o idioma precisar ser um que você conheça. Detalhes: Não upa com a magia. Magia de Ilusão. Ritual.
- **2 - Parede Falsa** — Descrição: Uma parede surge do nada no meio do caminho, sólida aos olhos, mas feita só de ar e luz. Efeito: Cria uma parede ilusória de 5m de largura e 3m de altura em até 10m, por 2 turnos. Ela bloqueia a visão, mas quem tentar atravessá-la passa direto e percebe a ilusão. Detalhes: Não upa com nível. Magia de Ilusão.
- **2 - Troca de Rostos** — Descrição: Dois rostos se soltam no ar, giram uma vez e pousam trocados, como máscaras trocando de dono. Efeito: Você e 1 alv em 10m trocam de aparência por 2 turnos. Quem interagir com um dos dois faz um teste de Manipulação; quem falhar acredita na troca. Detalhes: Não upa com nível. Magia de Ilusão.
- **2 - Invisibilidade Menor** — Descrição: Uma criatura que você tocar, se torna invisível até a magia acabar. Efeito: Ser invisível te dá vantagem em ataques contra quem não o vê, e da desvantagem a ataques de alvos que não o vêem. Exige concentração para manter, e a invisibilidade é quebrada se você atacar ou for atacado. Detalhes: Não upa com nível. Magia de Ilusão.
- **3 - Reflexos** — Descrição: Três duplicatas ilusórias de você aparecem no seu espaço. Efeito: Enquanto ativas, quando você receber um ataque deve girar 1d20 para saber se o ataque foi mirado em você ou em uma das duplicatas. Com 3 duplicatas você deve tirar um 6 ou mais. Com 2 um 8 ou mais. Com 1 um 11 ou mais. A duplicata só pode ser destruída por ataques que acertem ela, caso contrário ela ignora todo dano ou efeito. Dura 3 turnos. Detalhes: Não upa com nível. Magia de Ilusão.
- **4 - Medo** — Descrição: Cria uma imagem assustadora que amedronta alvos. Efeito: Aplica medo em alvos em um cone de 3m que não passam em um teste de sabedoria por 2 turnos. Alvos com medo não podem atacar, apenas se mover. Detalhes: Não upa com nível. Magia de Ilusão.
- **4 - Padrão Hipnótico** — Descrição: Você cria um padrão retorcido de cores que se entrelaça através do ar dentro de um cubo que hipnotiza alvos. Efeito: Cria um padrão de cores em cubo de 9m: quem falhar na resistência de Sabedoria fica enfeitiçado, incapacitado e com deslocamento 0 por 3 turnos. Exige concentração para se manter. Detalhes: Não upa com nível. Magia de Ilusão.
- **5 - Invisibilidade Maior** — Descrição: Uma criatura que você tocar, se torna invisível até a magia acabar. Efeito: Ser invisível te dá vantagem em ataques contra quem não o vê, e da desvantagem a ataques de alvos que não o vêem. Exige concentração para manter, a invisibilidade não é quebrada se você atacar ou ser atacado. Detalhes: Não upa com nível. Magia de Ilusão.
- **5 - Golpe Fantasma** — Descrição: Uma lâmina que não existe corta o ar e acerta em cheio — pelo menos na cabeça de quem acredita nela. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, ele acredita no golpe e sofre 5d6 de dano psíquico. Se passar, não sofre dano e percebe a ilusão. Detalhes: +1d6 de dano por nível. Magia de Ilusão.
- **6 - Véu de Escuridão** — Descrição: A luz da área se apaga de uma vez, como se alguém tivesse fechado uma cortina sobre o sol. Efeito: Cria uma área de 10m de escuridão ilusória por 2 turnos. Todos dentro da área ficam cegos. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Ilusão.
- **6 - Invisibilidade menor em Massa** — Descrição: A luz escorrega de todo o grupo de uma vez, e vocês somem da vista juntos, como se o lugar tivesse ficado vazio. Efeito: Você e aliados em uma área de 5m ao seu redor ficam invisíveis por 2 turnos. O efeito termina para quem atacar ou conjurar uma magia ofensiva. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Ilusão.
- **8 - Simulacro** — Descrição: Invoca o pior ou trauma de uma criatura a sua frente. A Amedrontando. Efeito: 1 alvo em 30m faz um teste de Sabedoria. Se falhar, ele fica amedrontado pela duração da magia. Todo turno ele deve passar em um teste de sabedoria, ou permanece amedrontado e recebe 4d10 de dano Psíquico. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Ilusão.
- **10 - Realidade Falsa** — Descrição: O mundo inteiro ao redor se dobra à sua vontade, e por alguns turnos o que é verdade é só o que você disser que é. Efeito: Tudo que os alvos veem, ouvem e cheiram em uma área de 30m é como você quiser, por 3 turnos. Quem entrar na área faz um teste de Sabedoria; quem falhar acredita na realidade falsa. Nada criado pela ilusão é real: um muro ilusório não segura ninguém e uma ponte ilusória não aguenta peso. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Ilusão.
- **10 - Vazio Infinito** — Descrição: Expande uma área imaginária que simula o fim do mundo em um espaço vazio, alvos dentro da área tem a mente arrancada. Efeito: Em 10m cria um cenário fictício que isola a visão de quem está dentro para com quem está do lado de fora. Dentro dessa área todos presentes, exceto o usuário e quem estiver tocando nele, recebem uma quantidade infinita de informações e estímulos, se não passarem em 3 testes de Sabedoria ficão paralisados por 3 turnos. A realidade paralela dura 1 turno. Detalhes: Não upa com nivel. Magia de ilusão.

Nota: versão final do usuário (06/12/2026) com ajustes em relação à proposta: saíram Duplo Ilusório, Terreno Falso, Miragem Coletiva, Porta Escondida, Véu da Mente e Prisão de Espelhos; entraram Escrita Ilusória (nv 1, Ritual), Invisibilidade Menor (nv 2), Reflexos (nv 3), Medo (nv 4), Padrão Hipnótico (nv 4), Invisibilidade Maior (nv 5), Simulacro (nv 8) e Vazio Infinito (nv 10); Disfarce Ilusório e Falso Tesouro viraram Ritual; Véu de Escuridão agora deixa todos dentro da área cegos; Invisibilidade em Massa foi renomeada para Invisibilidade menor em Massa. O Véu da Mente, que tinha sido destinado à Ilusão, não está nesta versão final e fica sem categoria por enquanto.

### 🔯 Invocação (17) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026, revisada em 07/12/2026)
Listadas aqui as principais magias de invocação. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Níveis 7 e 9 vazios.

- **1 - Teia** — Descrição: Um tapete grudento se espalha de sua mão pelo solo, criando uma superfície sedosa. Efeito: Cria uma teia em uma área de 5m em até 10m, por 2 turnos. Criaturas que entrarem na área precisam passar em um teste de Destreza ou ficam presas na teia: não podem se deslocar, mas ainda podem atacar e agir. A vítima pode tentar se soltar com um teste de Força 1× por turno. Caso passe no teste o deslocamento ainda é reduzido pela 1/2. Detalhes: +2m por nível. Magia de Invocação.
- **1 - Criar Ferramenta** — Descrição: Um pedaço de metal e madeira se junta no ar e toma forma na sua mão, pronto para usar. Efeito: Cria 1 ferramenta simples de metal ou madeira, de até 1m: uma corda, um martelo, uma pá, uma chave simples, uma picareta ou outra ferramenta comum. A ferramenta dura por 1 Uso ou até o fim da Run se não usar, e funciona como uma ferramenta normal. Detalhes: +1 Uso por nível. Magia de Invocação.
- **1 - Familiar Menor** — Descrição: Um bichinho pequeno feito de energia e matéria se forma ao seu lado e olha para você esperando ordens. Efeito: Invoca 1 Familiar Menor por 3 turnos. Exige concentração para ser mantido. O Familiar age gastando 1 das suas ações por turno, tem deslocamento igual ao seu e pode espionar, carregar coisas pequenas (1 slot de inventário) e ver e ouvir por você a até 30m. Ele não pode atacar. Ficha do Familiar Menor: FOR 4, DES 14, CON 8. HP 5. P.D 12. Tamanho Pequeno. Detalhes: +1 Familiar por 3 níveis. Magia de Invocação.
- **2 - Limo Ácido** — Descrição: Uma gosma verde e borbulhante se forma no chão e se arrasta na sua direção, deixando um rastro que chia. Efeito: Invoca 1 Limo Ácido por 3 turnos. Exige concentração para ser mantido. O Limo age gastando 1 das suas ações por turno, tem deslocamento igual à metade do seu e ataca com um pseudópodo, causando 1d6 de dano ácido corpo a corpo. Ficha do Limo Ácido: FOR 10, DES 8, CON 14. HP 20. P.D 11. Tamanho Pequeno. Detalhes: +1 Categoria de tamanho por 3 níveis. Magia de Invocação.
- **2 - Troca de Lugar** — Descrição: Você e um aliado piscam ao mesmo tempo e, quando abrem os olhos, estão um no lugar do outro. Efeito: Você troca de lugar com 1 aliado em até 10m, sem gastar deslocamento. O aliado precisa estar de acordo. Detalhes: +2m por nível. Magia de Invocação.
- **3 - Golem de Barro** — Descrição: O chão se levanta e toma forma de um boneco grande de barro, com dois braços grossos e nenhum rosto. Efeito: Invoca 1 Golem de Barro por 3 turnos. Exige concentração para ser mantido. O Golem age gastando 1 das suas ações por turno, tem deslocamento igual à metade do seu e ataca com um soco, causando 2d6 de dano contundente corpo a corpo. O corpo do Golem ocupa 2m e bloqueia a passagem: criaturas precisam passar em um teste de Potência Física para atravessar o espaço dele. Ficha do Golem de Barro: FOR 16, DES 8, CON 16. HP 40. P.D 13. Tamanho Médio. Detalhes: Não upa com nível. Magia de Invocação.
- **3 - Levitação** — Descrição: Um objeto ou uma pessoa começa a flutuar devagar, como se o chão tivesse soltado ela. Efeito: Levanta 1 objeto de até 1m ou 1 criatura voluntária até 5m no ar e a mantém suspensa por 2 turnos. Com 1 ação, você pode mover o alvo suspenso 5m em qualquer direção. O alvo desce devagar quando a magia acaba, sem sofrer Dano de Queda. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Invocação.
- **3 - Invocar Alimento** — Descrição: Você convoca alimento suficiente para se manter por um dia. Efeito: Convoca 1kg de comida e 2L de água no chão ou em um recipiente. O suficiente para alimentar 1 pessoa por 1 run. A comida é insossa mas é nutritiva. Ela estraga se a Run acabar e ela não for consumida. Detalhes: +1kg de comida / 2L de água por nível.
- **4 - Abrigo de Pedra** — Descrição: Pedras se juntam do chão e formam uma cabana sólida, com porta e teto, pronta para passar a noite. Efeito: Cria um abrigo de pedra de 3m × 3m em até 10m, que dura até o fim da Run. O abrigo protege do clima e de olhares de fora, e só quem você deixar entrar pode abrir a porta. Detalhes: Não upa com nível. Magia de Invocação.
- **4 - Corcel de Pedra** — Descrição: Pedras se juntam e tomam a forma de um cavalo, com crina de poeira e olhos acesos, esperando ser montado. Efeito: Invoca 1 Corcel de Pedra por 3 turnos. Exige concentração para ser mantido. O Corcel age gastando 1 das suas ações por turno, tem deslocamento igual ao dobro do seu e pode ser montado por 1 criatura. Em sua ação ele pode atacar com um coice, causando 1d8 de dano contundente corpo a corpo. Ficha do Corcel de Pedra: FOR 16, DES 12, CON 14. HP 30. P.D 13. Tamanho Grande. Detalhes: Não upa com nível. Magia de Invocação.
- **5 - Draco Menor** — Descrição: Uma criatura alada pequena desce do céu e pousa ao seu lado, com escamas cinzentas e olhos atentos. Efeito: Invoca 1 Draco Menor por 3 turnos. Exige concentração para ser mantido. O Draco age gastando 1 das suas ações por turno, tem deslocamento de voo igual ao seu deslocamento terrestre e ataca com uma mordida, causando 2d8 de dano perfurante corpo a corpo. Ficha do Draco Menor: FOR 14, DES 14, CON 14. HP 50. P.D 14. Tamanho Médio. Detalhes: Não upa com nível. Magia de Invocação.
- **5 - Jaula de Ferro** — Descrição: Barras de ferro brotam do chão ao redor do alvo e se fecham com um estrondo, formando uma jaula ou correntes. Efeito: Cria uma jaula ou correntes de ferro ao redor de 1 alvo em até 10m. O alvo precisa passar em um teste de Destreza ou fica preso dentro da jaula por 2 turnos, podendo tentar se soltar com um teste de Força 1× por turno. A jaula pode ser quebrada de fora: ela tem 30 de HP. Detalhes: Não upa com nível. Magia de Invocação.
- **6 - Portal Duplo** — Descrição: Dois círculos de luz se abrem no ar, um aqui e outro longe, e o que entra em um sai pelo outro. Efeito: Cria 2 portais em até 30m um do outro, por 3 turnos. Qualquer criatura que atravessar um portal sai imediatamente pelo outro. Exige concentração para ser mantido. Detalhes: Não upa com nível. Magia de Invocação.
- **6 - Clivar** — Descrição: Cria um corte invisível que viaja em linha reta. Efeito: Causa 4d12 de dano cortante a 20m em linha reta. Se o acerto for crítico arranca um membro do alvo. Se passarem em um teste de destreza, ainda sofrem metade do dano mas o membro não é arrancado. Detalhes: +1d12 de dano por nível. Magia de Invocação.
- **6 - Arremesso Telecinético** — Descrição: Uma força invisível agarra o que você apontar e o joga longe como se fosse uma pedra. Efeito: Arremessa 1 objeto de até 1m ou 1 criatura que falhar em um teste de Força em até 15m. O alvo arremessado voa até 15m e, se atingir uma parede, o chão ou outra criatura, causa 6d6 de dano contundente a quem for atingido. Quem for arremessado para cima e cair sofre o Dano de Queda. Detalhes: Não upa com nível. Magia de Invocação.
- **8 - Colosso** — Descrição: O chão treme e um gigante de pedra se levanta, com ombros largos como uma montanha e punhos do tamanho de portas. Efeito: Invoca 1 Colosso por 3 turnos. Exige concentração para ser mantido. O Colosso age gastando 1 das suas ações por turno, tem deslocamento igual à metade do seu e ataca com um soco, causando 3d10 de dano contundente corpo a corpo. O corpo do Colosso ocupa 3m e bloqueia a passagem: criaturas precisam passar em um teste de Potência Física para atravessar o espaço dele. Ficha do Colosso: FOR 22, DES 8, CON 20. HP 100. P.D 16. Tamanho Enorme. Detalhes: Não upa com nível. Magia de Invocação.
- **10 - Êxtase de Cortes** — Descrição: O céu escurece por um instante e diversas lâminas invisíveis fariam o que há no ambiente. Efeito: Invoca uma barragem de cortes em 100m que causa 6d10 de dano a todos que estiverem na área, ao redor de ti. Se passarem em um teste de destreza sofrem metade do dano. Detalhes: Não upa com nível. Magia de Invocação.

Nota: versão final do usuário (06/12/2026) com ajustes em relação à proposta: entrou Invocar Alimento (nv 3, nova); Limo Ácido cresce +1 categoria de tamanho por 3 níveis (regra confirmada); Familiar Menor ganha +1 por 3 níveis; Teia +2m por nível; Criar Ferramenta +1 Uso por nível; Troca de Lugar +2m por nível. Teletransporte só Troca de Lugar e Portal Duplo; telecinese só Levitação e Arremesso Telecinético. Níveis 7 e 9 vazios de propósito. Revisão do usuário em 07/12/2026: entrou Clivar (nv 6, nova); Dragão de Pedra (nv 10) saiu e entrou Êxtase de Cortes (nv 10, nova).

### ⚗️ Transmutação (15) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026)
Listadas aqui as principais magias de transmutação. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Níveis 7 e 9 vazios.

- **1 - Garras Afiadas** — Descrição: Suas unhas crescem e endurecem até virarem garras afiadas como lâminas. Efeito: Seus ataques corpo a corpo causam 1d6 de dano cortante por 2 turnos. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **1 - Olhos de Falcão** — Descrição: Seus olhos mudam e ficam dourados, enxergando cada detalhe à distância. Efeito: 1 alvo em 10m ganha Vantagem em testes de Percepção por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **1 - Pernas de Lebre** — Descrição: Suas pernas ficam mais fortes e leves, prontas para disparar. Efeito: 1 alvo em 10m ganha +5m de deslocamento por 2 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **2 - Corpo Elástico** — Descrição: Seu corpo amolece e estica como borracha, espremendo por qualquer fresta. Efeito: 1 alvo em 10m pode passar por frestas de até 10cm e não sofre dano de queda por 3 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **2 - Madeira em Pedra** — Descrição: A madeira sob sua mão endurece e vira pedra cinzenta, pesada e fria. Efeito: Transforma 1 objeto de madeira de até 1m em pedra por 3 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **3 - Encolher** — Descrição: Seu corpo encolhe até ficar do tamanho de uma criança pequena, leve como uma pena. Efeito: 1 alvo em 10m diminui 1 categoria de tamanho por 2 turnos e ganha Vantagem em testes de Furtividade. Detalhes: Não upa com nível. Magia de Transmutação.
- **4 - Armadura Viva** — Descrição: Sua pele endurece e vira metal, brilhando como uma armadura forjada no seu próprio corpo. Efeito: 1 alvo em 10m ganha +3 P.D por 3 turnos. Detalhes: Não upa com nível. Magia de Transmutação.
- **4 - Mão de Pedra** — Descrição: Um dos seus braços vira pedra maciça, pesado como um martelo. Efeito: Seus ataques corpo a corpo com esse braço causam 2d6 de dano contundente por 2 turnos. Detalhes: +1d6 de dano por nível. Magia de Transmutação.
- **5 - Regeneração** — Descrição: Sua carne se fecha sozinha, feridas somem e o corpo volta ao normal diante dos seus olhos. Efeito: 1 alvo em 10m recupera 10 de HP se estiver com o HP zerado. Detalhes: +10 de HP por nível. Magia de Transmutação.
- **5 - Braço Extra** — Descrição: Um braço novo brota do seu ombro, pronto para segurar mais uma coisa. Efeito: Você ganha 1 braço extra por 3 turnos e pode segurar 1 arma ou objeto a mais. Ganhando +1 slot de inventário. Detalhes: Não upa com nível. Magia de Transmutação.
- **6 - Petrificar** — Descrição: A pele do alvo endurece e vira pedra cinzenta, da cabeça aos pés. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, fica petrificado por 2 turnos: não pode agir nem se mover. Detalhes: Não upa com nível. Magia de Transmutação.
- **8 - Corpo de Fogo** — Descrição: Seu corpo vira chama viva, com a pele brilhando como brasas. Efeito: Você fica imune a dano de fogo por 3 turnos e seus ataques corpo a corpo causam +2d6 de dano de fogo. Detalhes: Não upa com nível. Magia de Transmutação.
- **8 - Transmutação Maior** — Descrição: O objeto sob sua mão muda de matéria, virando outra coisa por completo. Efeito: Transforma 1 objeto de até 2m em outro material à sua escolha — madeira, pedra, ferro ou vidro — até o fim da Run. Detalhes: Não upa com nível. Magia de Transmutação.
- **10 - Metamorfose Real** — Descrição: Seu corpo se dissolve e se refaz em outra forma, qualquer uma que você já tenha visto. Efeito: Você assume a forma de qualquer criatura que já tenha visto, até o tamanho Grande, por 3 turnos. Você ganha o deslocamento e o ataque natural da criatura, e mantém sua mente e suas magias. Detalhes: Não upa com nível. Magia de Transmutação.
- **10 - Parar o tempo** — Descrição: Você, por um breve momento, para o fluxo do tempo pra tudo, menos pra você. Efeito: Nenhum tempo se passa para as outras criaturas, enquanto você realiza 1d4 + 1 turnos de uma vez, durante os quais você pode usar ações e se mover normalmente. Essa magia termina se uma das ações que você fizer durante esse período ou qualquer efeito que você criar, afetar uma criatura diferente de você ou um objeto que esteja sendo vestido ou carregado por outro que não você. Além disso, a magia termina se você se mover para um lugar a mais de 300 metros do local onde você conjurou essa magia. Detalhes: Não upa com nível. Magia de Transmutação.

Nota: versão final do usuário (06/12/2026) com ajustes em relação à proposta: saíram Forma de Lobo (nv 3) e Forma de Urso (nv 6); Regeneração refeita — recupera 10 de HP só se o alvo estiver com o HP zerado, +10 de HP por nível; Braço Extra ganha +1 slot de inventário; Metamorfose renomeada para Metamorfose Real; entrou Parar o tempo (nv 10, nova). Níveis 7 e 9 vazios de propósito.

### 🔮 Adivinhação (18) — DEFINITIVO (versão final enviada pelo usuário em 06/12/2026)
Listadas aqui as principais magias de adivinhação. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Nível 7 vazio.

- **1 - Leitura Superficial** — Descrição: Seus olhos brilham por um instante e você escuta o pensamento mais alto da cabeça do alvo. Efeito: Você descobre o pensamento mais forte de 1 alvo em 10m no momento. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Detectar Armadilhas** — Descrição: O ar ao seu redor vibra onde algo está escondido, esperando alguém pisar. Efeito: Você descobre armadilhas em um raio de 10m por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **1 - Detectar Veneno** — Descrição: Uma mancha verde aparece sobre o que está envenenado, como se o veneno brilhasse. Efeito: Você descobre veneno em comida, bebida ou objeto em até 10m. Detalhes: Não upa com nível. Magia de Adivinhação.
- **2 - Elo Mental** — Descrição: Um fio invisível liga sua mente à de um aliado, e vocês conversam sem abrir a boca. Efeito: Você cria um elo telepático com 1 aliado em até 30m por 3 turnos. Vocês podem falar um com o outro em pensamento. Detalhes: Não upa com nível. Magia de Adivinhação.
- **2 - Detectar Passagens Secretas** — Descrição: As paredes sussurram onde há um vão escondido, uma porta falsa ou um corredor atrás da pedra. Efeito: Você descobre passagens secretas em um raio de 10m por 2 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **2 - Detectar Magia** — Descrição: Lança um pulso mágico que detecta magias na área. Efeito: Sente magia num raio de 9 metros e, com sua ação, vê a aura de cada criatura ou objeto mágico e descobre a escola de magia envolvida. Exige concentração para ser mantida. Detalhes: Não upa com nível. Magia de Adivinhação.
- **3 - Fragmento de Memória** — Descrição: Você mergulha na cabeça do alvo e puxa uma lembrança recente, como se folheasse um livro aberto. Efeito: Você descobre 1 memória recente de 1 alvo em 10m. O alvo faz um teste de Sabedoria; se passar, você não descobre nada. Detalhes: Não upa com nível. Magia de Adivinhação.
- **3 - Eco do Passado** — Descrição: O lugar mostra o que aconteceu ali, como uma imagem gravada no ar. Efeito: Você descobre o que aconteceu em uma área de 10m nesta Run. Detalhes: Não upa com nível. Magia de Adivinhação.
- **4 - Ver o Invisível** — Descrição: Seus olhos enxergam o que não está lá, e o invisível aparece como uma sombra clara. Efeito: Você enxerga criaturas invisíveis em um raio de 10m por 3 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **4 - Detectar Mentiras** — Descrição: A voz de quem mente soa falsa nos seus ouvidos, como uma nota desafinada. Efeito: Você sabe quando 1 alvo em 10m está mentindo, por 3 turnos. O alvo faz um teste de Sabedoria; se passar, você não percebe a mentira. Detalhes: Não upa com nível. Magia de Adivinhação.
- **5 - Clarividência** — Descrição: Seus olhos fecham e você vê outro lugar, como se estivesse lá. Efeito: Você vê e ouve um lugar que já conhece em até 100m, por 3 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **5 - Localizar Criatura** — Descrição: Uma bússola invisível aponta na direção de quem você procura, sem errar o rumo. Efeito: Você descobre a direção e a distância de 1 criatura que já conhece, em até 1km. Detalhes: Não upa com nível. Magia de Adivinhação.
- **6 - Visão Verdadeira** — Descrição: Seus olhos veem a verdade por trás de tudo, e nenhuma ilusão se sustenta diante deles. Efeito: Você enxerga através de ilusões e da escuridão em um raio de 10m por 3 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **6 - Presságio de Batalha** — Descrição: Um flash do futuro mostra o próximo golpe antes dele acontecer. Efeito: Você descobre a próxima ação de 1 alvo em 10m. Detalhes: Não upa com nível. Magia de Adivinhação.
- **8 - Olho Arcano** — Descrição: Um olho flutuante se abre no ar e voa para onde você mandar, vendo tudo por você. Efeito: Você cria 1 olho arcano que voa até 30m e vê e ouve por você por 3 turnos. Detalhes: Não upa com nível. Magia de Adivinhação.
- **8 - Leitura Profunda** — Descrição: Você mergulha fundo na mente do alvo e lê tudo o que está lá, sem deixar nada escondido. Efeito: Você descobre todos os pensamentos de 1 alvo em 10m no momento. O alvo faz um teste de Sabedoria; se passar, você descobre só o pensamento mais forte dele. Detalhes: Não upa com nível. Magia de Adivinhação.
- **9 - Sexto Sentido** — Descrição: Dá a um aliado um sexto sentido por um tempo imenso. Efeito: Durante 1 Save Point. Dá a um aliado vantagem em ataques, testes e resistências, impede que ele seja surpreendido e dá desvantagem a quem o atacar. Detalhes: Não upa com nível. Magia de Adivinhação. Ritual.
- **10 - Visão do Futuro** — Descrição: O futuro se abre diante de você como um caminho iluminado, e você vê o que vai acontecer antes de acontecer. Efeito: Você descobre o resultado de 1 ação antes de fazê-la, e pode contá-lo se foi positiva ou negativa (Garante o resultado contado). Detalhes: Não upa com nível. Magia de Adivinhação.

Nota: versão final do usuário (06/12/2026) com ajustes em relação à proposta: entraram Detectar Magia (nv 2, nova) e Sexto Sentido (nv 9, nova, Ritual); Visão do Futuro refeita — descobre o resultado de 1 ação antes de fazê-la e pode contá-lo se foi positiva ou negativa, garantindo o resultado contado. Nível 7 vazio de propósito; nível 9 preenchido.

### 🚹 Encantamento (16) — DEFINITIVO (versão final enviada pelo usuário em 07/12/2026)
Listadas aqui as principais magias de encantamento. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Níveis 7 e 9 vazios.

- **1 - Sussurro Insistente** — Descrição: Uma voz baixa sussurra na cabeça do alvo sem parar, atrapalhando cada pensamento dele. Efeito: 1 alvo em 10m tem desvantagem no próximo teste de Sabedoria. Detalhes: Não upa com nível. Magia de Encantamento.
- **1 - Amizade** — Descrição: Seu sorriso fica irresistível e o alvo sente que vocês são amigos de longa data. Efeito: Ganha vantagem em testes de carisma por 5 turnos. Detalhes: Não upa com nível. Magia de Encantamento.
- **1 - Risada Incontrolável** — Descrição: O alvo explode numa gargalhada que não consegue parar, segurando a barriga sem conseguir se concentrar em nada. Efeito: 1 alvo em 10m faz um teste de Inteligência. Se falhar, ele ri sem parar e não pode agir por 1 turno. Detalhes: Não upa com nível. Magia de Encantamento.
- **2 - Pesadelo Acordado** — Descrição: Os piores medos do alvo ganham forma diante dos olhos dele, mesmo ele estando acordado. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, fica com medo por 1 turno e não pode se aproximar de você nem atacar. Detalhes: Não upa com nível. Magia de Encantamento.
- **2 - Sono** — Descrição: As pálpebras do alvo pesam de repente e ele desaba no chão, dormindo no meio de tudo. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, dorme por 2 turnos e acorda se sofrer dano. Detalhes: Não upa com nível. Magia de Encantamento.
- **3 - Comando** — Descrição: Sua voz carrega uma ordem que o alvo não consegue desobedecer. Efeito: Você dá 1 ordem de 1 palavra a 1 alvo em 10m — "pare", "fuja", "ajoelhe", "largue" ou outra. O alvo faz um teste de Sabedoria; se falhar, ele obedece à ordem no próximo turno. Detalhes: +1 alvo simultâneo por nível. Magia de Encantamento.
- **3 - Memória Falsa** — Descrição: Você planta uma lembrança que nunca aconteceu na cabeça do alvo, e ela fica lá como se fosse verdade. Efeito: Você implanta 1 memória falsa em 1 alvo em 10m. O alvo faz um teste de Sabedoria; se passar, ele percebe que a memória é falsa. Detalhes: Não upa com nível. Magia de Encantamento.
- **4 - Dominação Breve** — Descrição: Sua vontade toma conta da mente do alvo por um instante, e ele faz o que você mandar. Efeito: 1 alvo em 10m faz um teste de Carisma. Se falhar, você controla as ações dele por 1 turno. Detalhes: Não upa com nível. Magia de Encantamento.
- **4 - Prisão Mental** — Descrição: A mente do alvo fica presa dentro de si mesma, sem conseguir mandar o corpo se mexer. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, fica preso na própria mente por 2 turnos: não pode agir fisicamente nem se mover, apenas conjurar magias. Detalhes: Não upa com nível. Magia de Encantamento.
- **5 - Palavra de Poder: Atordoar** — Descrição: Você diz uma palavra e o mundo do alvo gira, deixando ele tonto e sem reação. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, fica atordoado por 1 turno: não pode agir nem se mover. Detalhes: Não upa com nível. Magia de Encantamento.
- **5 - Paralisar** — Descrição: O corpo do alvo endurece de repente, como se tivesse virado estátua. Efeito: 1 alvo em 10m faz um teste de Constituição. Se falhar, fica paralisado por 2 turnos: não pode agir nem se mover. Detalhes: +1 Alvo por 3 níveis. Magia de Encantamento.
- **6 - Sugestão** — Descrição: Você planta uma ideia na cabeça do alvo, e ela parece ter nascido lá dentro. Efeito: Você sugere 1 ação a 1 alvo em 10m. O alvo faz um teste de Sabedoria; se falhar, ele cumpre a sugestão por 3 turnos, desde que a ação não seja obviamente fatal para ele. Detalhes: Não upa com nível. Magia de Encantamento.
- **6 - Confusão** — Descrição: A mente do alvo vira um emaranhado e ele não sabe mais quem é amigo e quem é inimigo. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, fica confuso por 2 turnos e ataca o alvo mais próximo dele, seja aliado ou inimigo. Detalhes: Não upa com nível. Magia de Encantamento.
- **8 - Apagar Memória** — Descrição: Você apaga uma lembrança da cabeça do alvo como se apagasse uma palavra de um papel. Efeito: Você apaga 1 memória de 1 alvo em 10m. O alvo faz um teste de Sabedoria; se passar, a memória não é apagada. Buffs e magias ativas antes disso que tenham duração de turnos ou exijam concentração são cancelados. Detalhes: Não upa com nível. Magia de Encantamento.
- **8 - Dominação Total** — Descrição: Sua vontade toma conta da mente do alvo por completo, e ele vira uma marionete nas suas mãos. Efeito: 1 alvo em 10m faz um teste de Sabedoria. Se falhar, você controla as ações dele por 1 turno. Detalhes: Não upa com nível. Magia de Encantamento.
- **10 - Palavra de Poder: Matar** — Descrição: Você diz uma palavra e a vida do alvo se apaga, como uma vela soprada. Efeito: 1 alvo em 10m com menos da metade do HP faz um teste de Constituição. Se falhar, ele morre instantaneamente. Detalhes: Não upa com nível. Magia de Encantamento.

Nota: versão final do usuário (07/12/2026) com ajustes em relação à proposta: Amizade refeita — vantagem em testes de carisma por 5 turnos; Risada Incontrolável com teste de Inteligência; Pesadelo Acordado com medo por 1 turno e sem atacar; Sono mantido (fica junto com o Pólen do Sono); Comando com +1 alvo simultâneo por nível; Dominação Breve com teste de Carisma; Prisão Mental permite apenas conjurar magias; Paralisar com +1 alvo por 3 níveis; Apagar Memória cancela buffs e magias ativas de duração/concentração; Dominação Total com controle por 1 turno (era 3). Níveis 7 e 9 vazios de propósito.

### ❇️ Cura (13) — DEFINITIVO (versão final enviada pelo usuário em 07/12/2026)
Listadas aqui as principais magias de cura. Independente de seus níveis ou categorias. Modelo de Skill: "Nível Mínimo de P.M - Nome" / "Descrição:" / "Efeito:" / "Detalhes:". Níveis 3 e 7 vazios.

- **1 - Toque Curativo** — Descrição: Suas mãos brilham com uma luz quente e a ferida do alvo se fecha diante dos seus olhos. Efeito: 1 alvo ao toque recupera 1d8 de HP. Detalhes: +1d8 de HP por nível. Magia de Cura.
- **1 - Luz Curativa** — Descrição: Um feixe de luz dourada sai da sua mão e envolve o alvo, fechando os ferimentos dele à distância. Efeito: 1 alvo em 10m recupera 1d6 de HP. Detalhes: +1d6 de HP por nível. Magia de Cura.
- **1 - Estancar Sangramento** — Descrição: O sangue para de escorrer e a ferida fecha na hora, como se nunca tivesse sangrado. Efeito: 1 alvo ao toque para de sangrar. Detalhes: Não upa com nível. Magia de Cura.
- **2 - Onda de Cura** — Descrição: Uma onda de luz se espalha ao seu redor e toca todos os aliados, fechando feridas leves. Efeito: Recebe 20 pontos de cura para distribuir entre os alvos na área de 20m. Detalhes: +20 de cura para distribuir por nível. Magia de Cura.
- **2 - Remover Veneno** — Descrição: O veneno sai do corpo do alvo como uma fumaça escura e se desfaz no ar. Efeito: 1 alvo ao toque remove a condição envenenado. Detalhes: Não upa com nível. Magia de Cura.
- **4 - Cura em Massa** — Descrição: Uma luz forte se espalha pelo grupo e fecha os ferimentos de todos de uma vez. Efeito: Cura alvos em 10m em 1d4 de HP. Detalhes: +1d4 por nível. Magia de Cura.
- **4 - Limpar Doença** — Descrição: A doença sai do corpo do alvo como uma sombra que se desfaz no ar. Efeito: 1 alvo ao toque remove 1 doença. Detalhes: Não upa com nível. Magia de Cura.
- **5 - Remover Maldição** — Descrição: A maldição se solta do alvo como uma corrente que se quebra e cai no chão. Efeito: 1 alvo ao toque remove 1 maldição. Detalhes: Não upa com nível. Magia de Cura.
- **6 - Proteção Vital** — Descrição: Uma barreira de luz envolve o alvo e segura os próximos golpes por ele. Efeito: 1 alvo em 10m ganha 10 de HP temporário por 3 turnos. Detalhes: Não upa com nível. Magia de Cura.
- **8 - Ressurreição** — Descrição: A luz envolve o corpo caído do aliado e o traz de volta, com os olhos abrindo de novo. Efeito: 1 aliado morto em 10m volta à vida com metade do HP. Não pode estar morto a mais de 1 semana. Detalhes: 1× por Run. Não upa com nível. Magia de Cura.
- **8 - Cura Massiva** — Descrição: Uma onda de luz se espalha ao seu redor e toca todos os aliados, fechando pesadas. Efeito: Recebe 700 pontos de cura para distribuir entre os alvos na área de 100m. Detalhes: Não upa com nível. Magia de Cura.
- **9 - Cura** — Descrição: Toca um alvo e cura seu corpo sem rodeios. Efeito: Toca um alvo e cura 70 de HP. Detalhes: Não upa com nível. Magia de Cura.
- **10 - Milagre** — Descrição: Uma luz perfeita envolve o alvo e tudo nele volta ao normal, como se nada tivesse acontecido. Efeito: 1 alvo em 10m recupera todo o HP e remove todas as condições negativas. Detalhes: Não upa com nível. Magia de Cura.

Nota: versão final do usuário (07/12/2026) com ajustes em relação à proposta: Toque Curativo com 1d8 (era 1d6); Onda de Cura refeita — 20 pontos de cura para distribuir em 20m, +20 por nível; Cura em Massa refeita — cura alvos em 10m em 1d4 de HP, +1d4 por nível; saíram Cura Maior (nv 3), Regenerar Membro (nv 3), Cura Crítica (nv 5), Cura Superior (nv 6) e Cura Divina (nv 8); Ressurreição só se o aliado não estiver morto a mais de 1 semana; entraram Cura Massiva (nv 8, nova — 700 pontos para distribuir em 100m) e Cura (nv 9, nova — 70 de HP ao toque). Níveis 3 e 7 vazios de propósito; nível 9 preenchido.

---



## 13. Raças (Raças, 30/11/2026–02/12/2026)

### Modelo de Raça (template vazio)
Biologia e RolePlay: Expectativa de Vida / Maturidade / Reprodução / Curiosidades. Características Raciais. Cultura e Origem: Origem / Costumes / Relação com Outras Raças. Variações.

Cada Raça possui suas especialidades e características únicas iniciais. Verifique-as antes de escolher usando o comando "/Raça" com o nome devido da raça escolhida.

### Humanos
- **Biologia e RolePlay** — Expectativa de Vida: 70 anos. Maturidade: 18 anos. Reprodução: Sexuada. 1 criança por vez. Curiosidades: Humanos são uma raça que se desenvolveu entre dragões e monstros, e ainda assim conseguiu manter a dominiancia, isso graças a seu instinto de sobrevivência afiado e capacidade adaptativa. Humanos não tem limitações verbais, então podem aprender qualquer idioma e costume. Alguns humanos podem desenvolver uma doença devida a infecção por mana. Desencadeia em humanos que nunca tiveram contato com magia durante toda sua vida, e após aos 50 anos ficam expostos a mana. É uma doença extremamente rara que causa a mudança na coloração da pele e sinais comuns de infecção.
- **Características Raciais** — *Perícia Marcial*: A raça tem naturalmente perícia em armas simples. *Adaptabilidade*: A partir do 2° teste de uma Perícia específica em uma "Run" você ganha vantagem na rolagem. *Fragilidade*: Aspectos físicos de humanos são quase randômicos, seu corpo pode decair muito abaixo do base. Pode reduzir atributos abaixo de 8. Habilitando redistribuição na criação da ficha.
- **Cultura e Origem** — Origem: Todos os humanos descendem de só 1 entidade. Primordialmente a entidade desceu dos céus e escolheu viver como homem, parte de seu poder se perdeu, sobrou apenas o suficiente para que se mutiplicasse. O que acontece é que ela envelhece, vive, trabalha, se reproduz e morre, diversas vezes. Sempre que morre ela reencarna, sem lembrança, sem memória, em outro lugar em outra linha do tempo. Outrora foi o próprio pai, a própria esposa, e o próprio filho. Costumes: Humanos não formam tribos, podem ser nômades, viver em cidades, sozinhos, terem 1 parceira, ou 10. Seus costumes são variados, mas são altamente influenciáveis pelo local que vivem, quem os cerca, as histórias que ouvem e até mesmo a aparência dos outros. Relação com Outras Raças: Sua adaptação permite que vivam tranquilamente com quaisquer outras espécies, em suas tribos, cidades, governos. Mas assim como são versáteis nesse aspecto, seu preconceito é igual, não tem rivalidade ou intriga com nenhuma raça específica, mas podem odiar a qualquer uma sem o mínimo motivo, inclusive e principalmente povos da própria espécie.
- **Variações** — Humanos não possuem variações de subraças, pois seu íntimo não é capaz de se desvinciliar da entidade original, não segmentam sua fórmula, e sim mudam a receita como um todo.
- **Resumo no arquivo**: Raça Média/Alta. Com muito desenvolvimento econômico e social, mas pouco poder bruto. Não possuem traços especiais, e são a base para a biologia humanoide.

### Anões
- **Biologia e RolePlay** — Expectativa de Vida: 210 anos. Maturidade: 54 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Quando nascem anões já recebem uma profissão, embora não comecem a trabalhar nela ainda. Entra na maturidade próximo aos 50 anos de vida, mas desde os 10, quando os primeiros pelos surgem no corpo, já estão na ativa. Sua visão é adaptada a cavernas, então podem enxergar no escuro tranquilamente. Seus estômagos quebram o álcool de bebidas e realizam uma "alquimia biológica" convertendo as moléculas simples de carbono em aminoácidos e proteínas, além de seu corpo aproveitar todas as calorias da bebida como reserva limpa.
- **Características Raciais** — *Perícia Marcial*: Anões possuem perícia em Martelos, escudos, armadura pesada. *Engenharia Instintiva*: Compreende intuitivamente mecanismos complexos. Vantagem em testes de Percepção, Intuição ou Investigação para Manipular e entender máquinas e mecanismos.
- **Cultura e Origem** — Origem: Anões são uma das raças mais antigas do mundo e sua origem é desconhecida. Viveram por muito tempo em tocas, de 500 anos pra cá saíram para superfície. Agora invés de ficarem isolados e presos nas cavernas, eles dominaram esses locais. Hoje em dia é difícil achar um túnel, ponte ou passagem subterrânea que não foi feita por um anão. Costumes: Anões costumam comemorar qualquer situação, com muita festa, bebida e comida. São bem receptivos com seus convidados, mas não toleram baderna e desrespeito, podendo facilmente mudar de personalidade em instantes quando tem seus trabalhos destruídos ou desrespeitados. Relação com Outras Raças: Anões se dão bem com a maioria das raças, mas culturalmente tem uma intriga pessoal com elfos: Os Anões constroem cidades nas montanhas, escavam túneis e extraem minérios. Os Elfos consideram as montanhas parte de um ecossistema sagrado e veem a mineração excessiva como uma mutilação da natureza. Diversas vezes entram em conflitos por sua forma de viver e choque de culturas.
- **Variações** — *Anão da Caverna* - *Ouvido Sísmico*: Enquanto em túneis, cavernas ou estruturas do tipo, anões tem +2 em testes de Percepção, por terem uma sensibilidade maior as vibrações do solo. *Anão da Montanha* - *Escalada*: Ganham +5m de deslocamento em biomas montanhosos e altos relevos. *Anão do Vulcão* - *Fornalha*: Tem naturalmente resistência a dano de fogo.
- **Resumo no arquivo**: Raça Pequena. Alto desenvolvimento estrutural, resistência física notável, afinidade com cavernas. Seu corpo é robusto e compacto, possuem cabelos longos e até às crianças tem barba.

### Meio Humano
- **Biologia e RolePlay** — Expectativa de Vida: 50 anos. Maturidade: 15 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Meios humanos tem uma média de vida menor, mas estranhamente possuem uma aparência jovem grande parte da vida. Só envelhecem após os 40 anos, por volta dos 30 teriam a aparência de uma criança com 15. Após os 40 anos seu corpo corre e envelhece rapidamente, murchando a cada ano. Isso tem ligação com sua sorte misteriosa, muitas vezes se pegam achando trevos de 4 folhas, e flores raras, olhando o relógio no momento em que as horas estão iguais, ou se encontrando em coincidências convenientes.
- **Características Raciais** — *Sorte*: Todo resultado em qualquer teste é arredondado para cima em +1. Sendo impossível tirarem 1 em um teste.
- **Cultura e Origem** — Origem: Meio Humanos começaram a surgir aleatoriamente ao longo das eras, sua gestação é sempre surpresa, não há como planejar um Meio humano, ele nasce quando tem que nascer, a pesar da reprodução funcionar, a gestação só será iniciada se houver um desejo extremamente forte pela existência dessa criança, se a mãe tiver dúvidas ou o pai, ela não vira não importa o quanto tentem. Costumes: Meio Humanos costumam formas famílias e viver com elas por toda sua vida, não em comunidades grandes. Seu orgulho beira a arrogância, então seus costumes são bem tradicionais, quase ritualísticos, mas não há nenhum específico. Relação com Outras Raças: Por serem Supremacistas, tem dificuldade em terem relações com outras raças, mas não possuem intrigas pessoais ou culturais com ninguém.
- **Variações** — Meio Humanos não possuem variações de sub raça, pois tem sorte de mais para precisarem mudar ou se adaptar a alguma situação, isso fez a raça continuar estável ao longo das eras.
- **Resumo no arquivo**: Raça Pequena. A pesar do nome, não tem ligações biológicas ou de parentesco com os humanos. São pequenos e ágeis, mas acima de tudo astutos e malandros. Possuem uma sorte invejável, normalmente são mercadores.

### Elfos
- **Biologia e RolePlay** — Expectativa de Vida: Indefinida. Maturidade: 150 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Embora elfos vivam muito, seus instintos reprodutivos se perderam ao longo do tempo, então raramente formam casais ou sequer reproduzem, e quando o fazem 1 Elfo nasce. Por isso a taxa de natalidade está em torno de 100 por ano, mesmo assim são uma das raças mais populosas do mundo. Elfos não possuem biologia comum, seu corpo está entre carne e planta, seu estômago produz um fungo que come os alimentos e libera magia, essa magia inclusive existe de forma condensada no peito dos elfos, esse é seu coração, uma esfera de luz que pulsa e joga mana líquida em suas veias. Por isso quando um Elfo se corta da a impressão que seu sangue é dourado, é a mana escorrendo. Caso seu coração seja destruído, o Elfo se transforma em pó, caso seja morto de outra forma seu corpo começa a brilhar intensamente após um tempo. Por esse motivo quando estão nervosos, ou em uma situação que seu coração dispara, seus olhos e sua boca podem brilhar levemente.
- **Características Raciais** — *Perícias Marciais*: Elfos tem naturalmente perícia em arcos de qualquer tipo. *Passo Féerico*: Elfos podem, 1× por turno, mergulhar em folhas e se teletransportar para algum lugar dentro de seu deslocamento total. Esse teletransporte não gera folga de deslocamento.
- **Cultura e Origem** — Origem: Elfos são criações diretas da mãe natureza, uma árvore atemporal que gera frutos de luz na borda do mundo, dizem que os primeiros elfos são sementes desses frutos, e se reproduziram pela terra. Costumes: Possuem uma grande ligação com a natureza, e a tratam como casa, então vivem em prol de manter toda flora e fauna funcionando perfeitamente, expulsando invasores e evitando destruição desnecessária. Eles caçam como animais, e plantam, inclusive se incluem na cadeia alimentar da floresta. Não são muito sociáveis com outros elfos, mas convivem em paz, porém raramente fazem amigos íntimos. Relação com Outras Raças: Elfos são esnobes com qualquer raça que não viva da floresta e pela floresta como eles, mas possuem uma intriga pessoal com os Anões. Eles acreditam que são brutos descivilizados, que mutilam e destroem a natureza com seu fanatismo geólogo.
- **Variações** — *Elfo da Floresta* - *Passo Estival*: Possuem cabelos amarelados e pele Clara. Ganham *vantagem* em testes de *Adestrar Animais*. *Elfo da Caverna* - *Passo Invernal*: Possuem cabelos prateados ou negros e pele negra. Não dormem e são imunes a sono mágico. *Elfo do Mangue* - *Passo Outonal*: Possuem cabelos castanhos ou esverdeados, e ele pele morena. Não tem seu deslocamento reduzido em terreno difícil. *Elfo do Mar* - *Passo Primaveril*: Possuem cabelos azulados e pele queimada de sol, avermelhada ou alaranjada. Não tem seu deslocamento reduzido no nado.
- **Resumo no arquivo**: Raça Alta/Grande. Grande ligação com a natureza, seu corpo está mais ligado com as plantas do que com carne e ossos, diria que seus tipos sanguíneos estam entre O+ e Fungo.

### Dendrideos
- **Biologia e RolePlay** — Expectativa de Vida: 60 anos. Maturidade: 10 anos. Reprodução: Sexuada. 100 Crianças por vez. Curiosidades: Dendrideos são meio anfíbios, portanto colocam ovos. Quando a fêmea engravida surgem ovos de suas costas, ovos minúsculos que no nono mês se desprendem das costas. Dentro da água eles terminam de se desenvolver por mais nove meses, no décimo oitavo mês total eles eclodem, e já são totalmente conscientes e autônomos. Dendrideos possuem um muco em volta de seu corpo, e devem mergulhar em água por 1 hora pelo menos uma vez por dia para não ressecarem. Possuem uma língua retrátil até entre os mais humanóides, que pode alcançar até 5 metros com facilidade e grudar em superfícies.
- **Características Raciais** — *Contra Venenoso*: Possuem resistência a dano venenosos. Podem com 1 ação, submergir suas armas no muco venenoso de sua pele, dando +1d4 de dano de veneno a suas armas até o fim da Run, ou até serem lavadas. *Pés Mola*: Podem pular o dobro do seu deslocamento sem gastos extras. Também podem escalar paredes totalmente verticais com o mesmo deslocamento padrão.
- **Cultura e Origem** — Origem: Uma raça antepassada que ficou congelada por eras e voltou na era atual. Embora possam ter uma aparência mais humanoide, não tem qualquer ligação com humanos ou outras raças humanóides. Costumes: São extremamente tribais, vivem em Vilas pequenas com cargos que dependem estritamente da conexão espiritual do ser. Constantemente são vistos realizando rituais, e tem opiniões bem antiquadas sobre todas as espécies. Relação com Outras Raças: Possuem uma repudia unilateral por Elfos do mangue especificamente, por serem territoriais e e tribais, enxergam os elfos como invasores que se vêem superiores. Essa repudia é mais como uma birra infantil por terras, do que um ódio mortal de fato.
- **Variações** — *Vermelho* - *Veneno*: Causa uma fome voraz no alvo por 1 turno, fazendo ele correr para comer a primeira coisa que vê pela frente. *Amarelo* - *Veneno*: Deixa seu alvo *Enfeitiçado* por 1 turno. *Verde* - *Veneno*: Paralisa um membro do alvo por 3 turnos. *Azul* - *Veneno*: Faz o alvo gritar contra sua vontade durante 3 turnos. (Força o alvo a fazer um teste de apresentação para distração). *Cinza* - *Veneno*: Causa uma sede horrível no alvo, que corre a e toma da primeira fonte de líquido encontrada.
- **Resumo no arquivo**: Raça Pequena/Média. Humanóides anfíbios, com características semi aquáticas. Alguns são semelhantes a anfíbios reais, como sapos e salamandras de 2 pernas. Outros possuem apenas um muco sobre a pele, ou nadadeiras e até mesmo guelrras. Sua biologia é variada.

### Rateis
- **Biologia e RolePlay** — Expectativa de Vida: 25 anos. Maturidade: 6 anos. Reprodução: Sexuada. 3 Crianças por vez. Curiosidades: Rateis tendem a ser acumuladores, então quase sempre estão com seus inventários lotados de todo tipo de tranqueira meramente interessante que encontram por aí. Seus dentes crescem durante toda sua vida sem parar, mais de 1 centímetro por mês, por isso eles mordem ferramentas metálicas e rochas para gastar os dentes.
- **Características Raciais** — *Coragem*: Rateis são pequenos, mas o que falta em tamanho sobra em valentia. São imunes a Intimidação, e possuem vantagem em testes do tipo. *Refúgio Improvável*: Usam uma ação para se esconder em pequenas frestas de qualquer objeto do cenário. Ganhando cobertura e evitando a mira de ataques a longa distância.
- **Cultura e Origem** — Origem: Isolados após uma grande fria, roedores de uma raça extinta foram obrigados a se mudar para o sub solo. Lá embaixo, expostos a forças mágicas desconhecidas, os pequenos roedores começaram a mudar. Seus corpos se tornaram humanoides, suas patas se tornaram mãos e adquiriram destreza para fabricar ferramentas e sua inteligência cresceu até que fossem capazes de construir comunidades complexas. Enquanto as grandes raças disputavam territórios e erguiam impérios, os ancestrais dos Rateis aprenderam a sobreviver nas frestas desses mesmos impérios. Costumes: A sociedade de Rateis costuma se organizar em tocas, comunidades que podem funcionar como famílias extensas, clãs, bairros ou pequenas cidades. Seus integrantes compartilham recursos, protegem os mais vulneráveis e mantêm reservas para tempos difíceis. Para eles, abandonar alguém da própria toca sem uma razão grave é uma das maiores desonras possíveis. Isso não significa que sejam todos altruístas. Existem rivalidades entre tocas, disputas por recursos, intrigas políticas e famílias que tentam monopolizar rotas comerciais. A lealdade é forte, mas geralmente começa com os seus. Relação com Outras Raças: Rateis possuem uma afinidade competitiva com goblins. Ambos são parecidos em seu estilo de sobrevivência, mas por diversas vezes eles competem com os goblins por locais, tesouros e alimentos.
- **Variações** — *Ratoides* - *Brutamontes*: São os maiores da espécie, podendo medir até 1m. Podem atacar com uma mordida que causa +1d4 de dano necrótico, e se encaixa como ataque desarmado. *Murinos* - *Buraco de Chave*: São os menores da espécie, mais leves e esguis. Ganham *vantagem* em testes de furtividade enquanto se desloca. *Esquilidos* - *Tribo da Árvore*: Possuem mais pelos e uma cor mais castanha avermelhada. Esquilidos tem um deslocamento de escalada igual metade de seu deslocamento terrestre. *Hamurinos* - *Bolsa de Pelos*: De corpo compacto, pelagem densa e bochechas expansíveis. Podem carregar itens na boca, +2 Slots de Inventário, 1 em cada bochecha. Itens com até 50% do seu tamanho.
- **Resumo no arquivo**: Raça Minúscula. Possuem traços semelhantes a roedores, como rostos esguios, dentes proeminentes e narizes pontudos. Vivem em ruínas, esgotos e qualquer lugar abandonado. São extremamente organizados, mas gananciosos.

### Harpideos
- **Biologia e RolePlay** — Expectativa de Vida: 70 anos. Maturidade: 14 anos. Reprodução: Sexuada. 2 Crianças por vez. Curiosidades: Por seus ossos leves, Harpideos podem ficar em pé facilmente em locais que não seguraria nem um cão, como um varal, a borda de uma telha, o topo de uma placa ou haste de bandeira. Os machos dessa espécie mal chegam a pesar 20kg. Percebem mudanças nas correntes de ar, antecipando rajadas, turbulências e alterações climáticas próximas. Não é previsão sobrenatural do futuro, mas uma combinação de sensibilidade e experiência.
- **Características Raciais** — *Perícia Marcial*: Harpideos possuem perícia em arcos, bestas, lanças e armas Leves. *Vôo*: Possuem um deslocamento aéreo igual seu deslocamento terrestre. Esse vôo por base não gera sobra de deslocamento.
- **Cultura e Origem** — Origem: Uma fenda na realidade criou um vazamento do plano elemental do ar para o mundo, uma tempestade mágica resultado dessa fenda teria alterado uma população humanoide inteira, concedendo-lhe a anatomia necessária para dominar o ar. Os Harpídeos acreditam que o vento não lhes pertence: eles apenas aprenderam a negociar com ele. Costumes: São uma raça bem tradicional, foram tribos em copas de árvores, topos de montanha, ou casas suspensas por algum mecanismo ou torre. Mas nem todos são assim, eles são divididos em 3 tribos principais. Os altaneiros são os clássicos tribais, respeitam esse modo de vida e preferem viver entre o céu. Os errantes acham que o céu não deve limitar seu movimento, então variam entre o céu e a terra, vivendo entre cidades e interagindo com outras raças. Já os terrenos valorizam mais a luta e contrução terrestre, defendem que os Harpideos não devem ser definidos por suas asas e penas. Relação com Outras Raças: Para muitos Harpídeos, o céu não pode ser propriedade exclusiva de um rei, de um clã ou de uma raça. O direito de voar e atravessar as correntes de ar é considerado uma liberdade ancestral. Isso deu origem ao Direito ao Céu, um conjunto de costumes que protege viajantes aéreos e estabelece regras para o uso de rotas, ninhos e pontos de pouso. *Rotas livres*: nenhuma comunidade pode proibir completamente a passagem de viajantes sem uma justificativa grave, como uma guerra ou uma ameaça real. *Ninhos invioláveis*: atacar um assentamento durante uma cerimônia, nascimento ou período de muda é considerado uma desonra especialmente grave. *Hospitalidade nas alturas*: um viajante surpreendido por uma tempestade pode solicitar abrigo em um ninho, mesmo que pertença a um clã rival. *Desafio das Correntes*: disputas entre líderes podem ser resolvidas por uma competição aérea, uma travessia perigosa ou uma prova de habilidade, em vez de uma guerra aberta.
- **Variações** — *Aquinos* - *Rasante*: São mais brutos, relacionados a caça e captura. Dobra seu deslocamento ao voar de uma superfície alta para uma baixa. *Nocturnos* - *Sentinela*: São menores e mais robustos. Ganha +2 em testes de Furtividade enquanto estiver voando. *Vultrinos* - *Carniçal*: São os maiores da espécie, possuem poucas penas e são magros. Se desenvolveram alimentando-se de carcaças. Possuem garras afiadas nos pés e podem golpear com elas, dando +1d4 de dano cortante. *Troquideo* - *Acelerado*: São os menores da espécie. Seu vôo gera sobra de deslocamento.
- **Resumo no arquivo**: Raça Média. Possuem um corpo leve, ossos ocos, um peitoral avantajado com uma caixa torácica proeminente. Tem penas pelos braços que se estendem e forma um arco até às axilas. São uma raça aérea, que possuem costumes de aves, mas vivem como homens.

### Goblin
- **Biologia e RolePlay** — Expectativa de Vida: 60 anos. Maturidade: 8 anos. Reprodução: Assexuada. 3 Crianças por vez. Curiosidades: Goblins tem seu interior corporal banhado a ouro, mas um ouro de tolo sem valor. Seu corpo se alimenta e reconstrói seu tecido ao ingerirem, a pesar desse feito ainda possuem órgãos de carne, pele e sangue, o ouro apenas reveste a camada interna e as tripas. Por isso Goblins buscam e estocam ouro, pois se alimentam do tal. Goblins também sentem fome de comida como qualquer outro ser vivo, sua alimentação metálica é puramente um aperitivo viciante. Sua reprodução acontece a partir do ouro, as fêmeas se atolam com ouro e geram um ovo com casca dourada no vente, o ovo é posto em um poço de lama, e a lama faz os ovos chocarem, e os Goblins nascem. São inúteis até sua maturidade.
- **Características Raciais** — *Perícia Marcial*: Goblins possuem perícia em adagas, arcos curtos e cimitarras. *Esguios e irritantes*: +6 em testes de Furtividade.
- **Cultura e Origem** — Origem: Goblins nasceram do desejo ganancioso de uma divindade antiga, que todo ouro do mundo viesse até ele andando. Essas criaturas pequenas e rasteiras surgiram em diversos lugares do mundo de baús, bolsas e pilhas de mineração. Desde então são tratadas como pragas que se ploriferam na riqueza, mesmo que muitos já tenham abandonado esse lado ganancioso, ele ainda existe em seu íntimo. Costumes: Goblins costumam reproduzir em larga escala, quando as fêmeas atingem a maturidade já põem seus primeiros ovos, os machos são responsáveis por coletar todo ouro necessário para isso. Isso faz com que eles se ploriferam rápido, e por isso não são muito apegados com a vida. Em diversas tribos de Goblins o sacrifício vivo ainda é uma prática rotineira. Relação com Outras Raças: Possuem uma péssima relação com todas as raças. São vistos como pragas e esse "preconceito" não mudou em nenhum lugar. Os Goblins mais "honestos" e civilizados não são tão comuns em Vilas de outras raças, eles vivem entre si, os que mais são visto são os ladrões, baderneiros e ladinos. Embora mal visto, não tem intriga pessoal com nenhuma raça, mas também não tem fascínio.
- **Variações** — *Gremlins* - *Pesadelos*: Gremilins são Goblins que possuem uma ligação oculta com o místico, costumam aparecer no sonho das pessoas quando um desastre está para acontecer envolvendo eles mesmos. São imunes a serem *Encantados*. *Goblinoides* - *Ganancioso*: Goblinoides são a forma mais comum de Goblins. Foram tribos e ataques em grupo, sozinhos não representam tanta ameaça, mas quando se juntam em mais de 3, todas as rolagens de ataque dos Goblins presentes podem ser compartilhadas (Ou seja, se 1 acertar, todos poderão). *Brutes* - *Gaiola Goblin*: São os maiores Goblins da espécie, brutamontes que buscam o combate para o ganho de ouro, invés do furto e sequestro. Um Goblin Brute tem vantagem em testes de ataque contra alvos que tem mais "Gold" que ele.
- **Resumo no arquivo**: Raça Pequena. Criatura feita de carne e metal, tem um fascínio biológico por ouro, pois seu corpo é praticamente feito disso. Além de territoriais, não são muito racionais.

### Entopos
- **Biologia e RolePlay** — Expectativa de Vida: 10 anos. Maturidade: 2 mêses. Reprodução: Sexuada. Dezenas de crianças por vez. Curiosidades: Entopos não criam seus filhos, botam dezenas de ovos por gestação e largam os ovos lá, sequer os protegem. Acreditam que criar os filhos ou chocar os ovos deixam a cria fraca, de profana o estigma da espécie. Entopos podem procriar com qualquer espécie, e procriar com um Entopo sempre vai gerar um Entopo.
- **Características Raciais** — *Perícias Marciais*: Possuem perícia em armas pequenas e escudos. *Exoesqueleto*: Possuem uma P.D natural (sem armadura) de 13 invés de 10.
- **Cultura e Origem** — Origem: Entopos são descendentes de uma raça de insetos antigos que se adaptaram a tudo que comeram. Ao longo do tempo ao se alimentarem de outras raças foram desenvolvendo características físicas humanóides, alguns até parecem humanos de fato com características Insectoides. Se ficaram nessa forma e agora vivem em colônias comandadas por 1 rainha. Costumes: Entopos vivem em qualquer lugar que possam se esconder e se ploriferar. Tocas subterrâneas, árvores ocas, cavernas, locais abandonados, a opção mais segura possível. Relação com Outras Raças: Tem uma relação predatória com elfos e humanos, pois destroem plantações em busca de comida e expedições, invadem árvores e atacam o solo. Não fazem por mal, mas são constantemente impedidos por essas raças por destruírem seu sustento e suas crenças em prol do benefício próprio.
- **Variações** — *Cascudo* - *Aerock*: Possuem um corpo mais robustos e "espinhos" promeinentes pelo corpo, até chifres. Seu exoesqueleto garante +2 de P.D para eles. *Dragona* - *Fly*: Tem o corpo mais esguio e possuem asas feitas para Velocidade. Possuem um deslocamento de vôo igual o dobro do seu deslocamento base. Não acumulam sobra e só podem voar 1× por turno. *Sangrã* - *Sanguessugas*: Possuem um ferrão em algum lugar do corpo que podem usar para atacar, se alimentam de sangue e caso ataquem com o ferrão como um ataque desarmado causa sangramento por 2 turnos. *Aracne* - *Teia*: Seu corpo semelhante a um aracnídeo, possui 2 pares extra de olhos e um quadril proeminente. Podem lançar *Teia* como ação sem gastar P.M, mas também não escalam níveis de magia. *Entes* - *Six packs*: A linhagem que mais se plorifera, possuem um corpo segmentado em abdômen e torço superior, presas ao lado da mandíbula ou lábios, antenas e uma força fora do normal. Normalmente são operários ou soldados. Adiciona +1× na capacidade de carga. *Butterfly* - *Asas encantadoras*: Carregam asas multicoloridas que permitem um deslocamento de vôo de até 3m por turno. Quando balançam as asas soltam um polem com feromônios que encantam alvos em até 3m por 1 turno, ou enquanto permanecerem na área. O polem só pode existir em 1 área por vez. *ZoomBee* - *Néctar Real*: Possuem um porte real, magestoso, somente essa linhagem pode se tornar rei ou rainha de colônia, pois produzem um néctar que pode curar um alvo em 1d8, 1 vez por turno. O néctar também transforma alguém dessa linhagem em uma rainha ou um rei.
- **Resumo no arquivo**: Raça grande. Humanoides com exoesqueletos parciais, antenas sensoriais e mandíbulas ou apêndices especializados conforme a linhagem. Sua diversidade permite corpos muito distintos dentro da mesma raça ampla. Sua aparência é similar a de insetos e artrópodes.

### Meio Orc
- **Biologia e RolePlay** — Expectativa de Vida: 100 anos. Maturidade: 14 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: A maioria dos Meio Orcs vivem até seus últimos dias, pois, mesmo isolados em um deserto sem água ou comida, seu corpo que, naturalmente sofre de um ódio monstruoso, usa esse mesmo ódio para produzir nutrientes que o sustentam por décadas. Embora não carreguem a categoria de Monstros, são descendentes de tal, mas podem gerar seus próprios descendentes de maneira comum, sem depender de atos grotescos de seus parentes próximos, a copula entre meios Orcs não gera a morte da progenitora.
- **Características Raciais** — *Perícia Marcial*: Possuem perícias em Machados, Martelos, Espadas, Lanças e Armas e Armaduras pesadas. *Ira*: Entra em um modo de fúria por 3 turnos. Causa +1d4 de dano em ataques físicos. *Fome de Raiva*: Ao passar em um teste de Intimidação qualquer, cura 1d4 de H.P. *Retorno Odioso*: 1× por Run invés de cair ao chegar em 0 pontos de H.P, retorna com 1 ponto de vida.
- **Cultura e Origem** — Origem: Orcos monstruosos invadem vilas, saqueiam, matam, e maculam. O resultado dessa copula profana gera a morte da mãe e o nascimento de um Meio Orc. Há também aquelas que buscam os Orcos para dar origem a meios Orcs, mas isso é um caso isolado. Costumes: Meios Orcs muitas vezes tem a prática de usar ervas de todo tipo para acalmar um pouco esse ódio biológico. Águas termais, seções de terapia, nem todos recorrem as ervas, mas todo meio Orc tem algum meio de aliviar o estresse constante. Relação com Outras Raças: Meio Orcs são vistos como brutos desordenados pela maioria dos povos, graças a seu passado e seus descendentes. Por isso raramente são vistos em posições ou status que não envolvem militarismo, guerra ou morte de alguma forma.
- **Variações** — Meios Orcs não possuem variações de subraças, todas as espécies de Orcos geram Meio Orcs iguais. Assim como crias de Meio Orcs são meio Orcs comuns.
- **Resumo no arquivo**: Raça Enorme. Banhados em sangue, escravos de sua origem, resultados da cruza de um Orco monstruoso e qualquer outra raça menor. Ao nascerem suas mães morrem, seu corpo absorve nutrientes através do ódio.

### Condilurian
- **Biologia e RolePlay** — Expectativa de Vida: 60 anos. Maturidade: 20 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Vivem no subsolos criando túneis e passagens subterrâneas, são escavadores profissionais. Sua visão é deteriorada graças a eras e eras vivendo no escuro absoluto, isso não resultou em uma raça com visão no escuro, e sim em uma raça que não precisa da visão, todos os membros dessa raça possuem uma pseudo cegueira. Em troca, seus narizes são extremamente sensíveis a qualquer cheiro ou vibração, podem sentir vibrações a quilometros, prever tremores terrestres e desabamentos.
- **Características Raciais** — *Escavador*: Possuem um deslocamento de escavação igual seu deslocamento comum. Sempre que entram em um buraco tem que sair em algum lugar. *Pás de aço*: Suas garras funcionam como pás, atacar com suas garras causa +1d4 de dano perfurante. *Nosensor*: Possuem *vantagem* em testes de Percepção e Natureza então estão dentro da terra.
- **Cultura e Origem** — Origem: Um povo desconhecido que adaptam a vida subterrânea. Viveram nas sombras por muito tempo até que um grande deslizamento revelou alguns de seus postos abaixo do solo, desde então eles fazem trabalhos para a superfície em troca de viverem sobre seus pés. Costumes: Costumam dormir debaixo da terra mesmo vivendo em sociedades "superiores", mesmo quando não há onde cavar eles sempre carregam vasos de flores com terra fresca. Relação com Outras Raças: De vez em quando acabam esbarrando com tocas e túneis de Rateis, o que os faz terem que mudar toda rota. Por esse motivo possuem uma rivalidade unilateral com essa raça, visto que os Rateis não se incomodam com os buracos e escavações em sua área.
- **Variações** — Essa raça não possui variações de sub raças.
- **Resumo no arquivo**: Raça Média/Alta. Possuem um corpo humanoide, um nariz grande e avermelhado. Poucos pelos e uma concentração grande de gordura corporal. São escavadores profissionais, criam túneis e cavernas imensas, cidades subterrâneas e bolsões de água. Suas mãos possuem unhas resistentes como pás.

### Golias
- **Biologia e RolePlay** — Expectativa de Vida: 1.000 anos. Maturidade: 50 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: A gestação de Golias duram por volta de 108 meses. Por isso sua população tende a ser muito precaria, e eles valorizam suas mulheres e suas crianças mais que tudo. Seus órgãos internos são segmentados como rochas, pulsão como placas tectônicas, faz seu metabolismo ser lento, alguns dormem pelo menos 15 horas por dia.
- **Características Raciais** — *Perícia Marcial*: Golias possuem perícias em armas Grandes, Pesadas e muito pesadas. Armaduras médias e leves. *Pele de Pedra*: Usam sua reação para reduzir um dano recebido o em 1d12 + Modificador de Constituição. *Gigantesco*: Causa +1d4 de dano de criaturas com uma categoria de tamanho menor que a sua.
- **Cultura e Origem** — Origem: Golias descendem de qualquer raça com Dna gigante, esse Dna pode ter chegado por qualquer meio, desde experiências alquimicas a reprodução. Costumes: Golias são Politeístas, então adoram diversas divindades. Sua cultura envolve rituais e cultos frequentes, então são extremamente devotos. Relação com Outras Raças: Possuem uma relação de Parceria com anões, por ambos viverem em ambientes de mineração e rochedos, acabam trabalhando juntos para colocarem as coisas no lugar e abrir caminho.
- **Variações** — Golias não possuem variações de sub raça.
- **Resumo no arquivo**: Raça Gigante. Uma mutação genética, não possuem uma aparência fixa, mas sua biologia é mais semelhante a uma rocha do que a um ser vivo. São meio gigantes que carregam Dna dos Gigantes, mas não o suficiente para serem raça pura. Esse Dna em pouca quantidade gera uma mutação, não uma espécie.

### Chelune
- **Biologia e RolePlay** — Expectativa de Vida: 190 anos. Maturidade: 15 anos. Reprodução: Sexuada. 5 Crianças por vez. Curiosidades: Chelunes põem ovos em locais específicos e cuidam deles com suas próprias vidas. Muitos deles são reservados, e não criam seus filhotes, quando eles nascem ficam por conta e risco. São nômades viajantes, pois moram em seus cascos nas costas.
- **Características Raciais** — *Perícia Marcial*: Possuem perícia em escudos e armas pesadas. *Sobreescudo*: Seus casos adiciona mais resistência a seus corpos, possuem uma armadura natural de P.D 17, mas não podem usar outras armaduras e nem adicionam o modificador de destreza. *Defesa Reclusa*: Podem entrar em seu casco e se esconder, nessa forma não pode atacar, se mover nem realizar qualquer outra ação naquele turno, mas sua P.D aumenta em 4 pontos.
- **Cultura e Origem** — Origem: Chelunes são descendentes da antiga divindade tartaruga. Não possuem qualquer ligação com energia divina a pesar disso. A divindade tartaruga era um avatar vazio que movia o mundo no espaço o mantendo em órbita, Chelunes nasceram quando seu trabalho já não era mais necessário, e sua vontade e corpo se dividiu em 4 seres, os primeiros Chelunes. Costumes: Chelunes vivem em diversos locais e ambientes, embora necessitem de umidade, não são todos que são adeptos ao mergulho ou ao super hidratação. Por seu longo período de vida e envelhecimento prolongado, a maioria dos Chelunes mais velhos buscam aprendizes mais jovens de sua especie ou de qualquer outra. Relação com Outras Raças: Possuem uma afinidade com raças aquáticas, pois passam grande parte do tempo na água ou próximo a lugares com muita água, então ajudam a flora e fauna local a se desenvolverem e por meio beneficiam o povo marinho.
- **Variações** — *Marine* - *Nado*: Possuem deslocamento de nado igual 2× seu deslocamento terrestre. +5 em testes de Fôlego. *Jabuti* - *Robusto*: Grandes e pesados, são Chelunes cem por cento terrestres. Possuem um ataque de garra que causa 1d6 de dano cortante + modificador como ataque desarmado. *Corcovo* - *Anfíbio*: São semi aquáticos, possuem deslocamento de nado e escavação igual seu deslocamento terrestre.
- **Resumo no arquivo**: Raça Alta. Tartarugas humanóides, possuem um rosto anfíbio com poucas características humanóides, geralmente os olhos ou cabelos, possuindo mãos comuns. Carregam suas casas em suas costas. Possuem um casco que além de os proteger, os abrigam. Não fazem tribos, pois a possuem um instinto nômade.

### Malditos
- **Biologia e RolePlay** — Expectativa de Vida: 100 anos. Maturidade: 18 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Embora sejam predominantemente humanóides, sua forma é confusa e aleatória, visto que sua descendência não é a mesma para todos os membros dessa raça, podem ser minotauros, homens verdes com olhos rosas e antenas azuis, ou simplesmente um humano comum.
- **Características Raciais** — *Perícia Marcial*: Ganham perícia com espadas longas, lanças e machados. Armaduras também. *Linhagem Demoníaca*: Possuem resistência a dano de fogo naturalmente.
- **Cultura e Origem** — Origem: São descendentes de Maldições, como frutos de um pacto com uma entidade diabólica, seres com maldições infernais, entidades demoníacas, qualquer linhagem que carregue uma maldição demoníaca pode gerar um "Maldito". Costumes: Não formam tribos, grupos, dificilmente casais. São seres que vivem nas sombras dos outros e são frutos do mau agouro da família, não há motivo de celebração. Relação com Outras Raças: Embora de uma linhagem maldita não possuem intrigas com outras raças naturalmente. Alguns humanos os temem, temem que seu filho surja como um Maldito, que interajam com um, mas devido a sua origem é de se esperar.
- **Variações** — *Linhagem Asmodeus* - *Profano*: Vieram de uma linhagem manchada por uma maldição encarnada, nova ou geracional. *Linhagem Lucifero* - *Maculado*: São os descendentes de alguma entidade demoníaca. Possuem *Vingança diabólica*, que usa sua reação para aplicar um dano de fogo a alguém que lhe atacou, que pode ser conjurado usando P.M normalmente. Causa 1d4 de dano de fogo por nível. *Linhagem Zariel* - *Corrompido*: Vieram de humanóides que se renderam aos poderes demoníacos e acabaram de corrompendo, de seres que abraram o mau e as trevas.
- **Resumo no arquivo**: Raça Média/Grande. Uma raça cuja existência deriva de uma maldição ancestral. Seus membros podem ser descendentes de humanos corrompidos, vítimas de pactos ou herdeiros de uma entidade antiga. São os clássicos "Demônios".

### Noctívagos
- **Biologia e RolePlay** — Expectativa de Vida: 80 anos. Maturidade: 18 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Noctívagos se alimentam de sangue que carrega mana, pois seus corpos possuem um coração líquido, que não é capaz de bombear sangue naturalmente sem mana por combustível, então esse alimento os mantém vivos, além do sabor ser maravilhoso. Criam ninhos em árvores enormes ou em Torres extensas, vivendo sempre acima do solo, longe suficiente para escapar da civilização comum. Possuem um sangue anticoagulante, o que faz criaturas que ingerirem sangrarem pela boca e olhos sem parar, assim como feridas sangrarem muito mais que o comum.
- **Características Raciais** — *Vôo*: Possuem um deslocamento de vôo igual seu deslocamento terrestre. *Sanguessugas*: Sua mordida drena sangue, causando dano necrótico igual a 2d6 e curando na mesma medida do dano. 1× por turno. *Visão Noturna*: Possuem uma visão aprimorada no escuro, podem enxergar no escuro total como se fosse dia.
- **Cultura e Origem** — Origem: Surgiram na pré história como uma raça gigante devoradora de sangue. Seus corpos se adaptaram a estrutura humanoide, seus apêndices para vôo se tornaram asas em suas costas, enquanto suas presas e garras se afiam para caçar com mais elegância. Costumes: O mais clássico e certeiro, seus corpos funcionam e descansam melhor enquanto estão de ponta cabeça, então costumam dormir assim. Embora seus períodos de sono durem entre 2 a 4 horas isso já é o suficiente para se recuperarem completamente, já que só dormem a luz do dia. Relação com Outras Raças: Possuem uma relação de predador e presa com qualquer criatura com afinidade mágica que possua sangue correndo pelas veias. E quanto as outras raças, no máximo negócios, seus copos e exércitos são muito bem estruturados, então a burocracia envolvendo amizades com outros povos e bem trabalhada quando necessária.
- **Variações** — Noctívagos não possuem variações de sub raça.
- **Resumo no arquivo**: Raça Média/Alta. Seres Hematófagos com asas esqueléticas nas costas, unhas e presas compridas. São caçadores noturnos que se alimentam de sangue banhado a mana, o que gera uma tribo com uma seletividade alimenta rara, ou exércitos de genocidas. São extremamente hierárquicos e possuem uma postura selvagem e agressiva.

### Teogênitos
- **Biologia e RolePlay** — Expectativa de Vida: Indefinido. Maturidade: Indefinida. Reprodução: Assexuada. Quantidade indefinida. Curiosidades: Teogênitos se reproduzem de forma assexuada, mas a verdade é que nem enxergam isso como Reprodução. Alguns ainda vivem a vida, e tentam formar famílias, criar crianças, amar alguém, mas em seu cerne queima uma chama que abastece a máquina que os mantém vivos, o circuito divino que os mantém funcionando.
- **Características Raciais** — *Perícia Marcial*: Possuem perícia em espadas, lanças, cimitarras, escudos e armaduras. Arcos e Bestas também. *Perícia Racial*: Possuem +1 em testes de Arcanismo e Religião. *Abençoados*: Carregam bençãos roubadas, algumas ofertadas. Ganham 1 benção inicial. *Núcleo Divino*: Suas engrenagens divinas permitem que convoque "Chama sagrada" gratuitamente 1 × por combate (Sem custo de ações ou p.m).
- **Cultura e Origem** — Origem: Um povo antigo viveu abaixo do porão dos deuses por muito tempo comendo de suas migalhas, sem nem mesmo os tais terem conhecimento. Quando os deuses ascenderam aos céus e aos outros planos, esses invadiram as ruínas e saquearam itens dos deuses durante a mudança. Teogênitos nascem da vontade de uma alma de ascender o plano divino, um corpo "mecânico" unido a carne e uma alma viva, com o tempo pararam de procriar, e agora novos Teogênitos são feitos apenas de guerreiros, mercadores, camponeses ou nobres mortos recentemente. Costumes: São extremamente colecionadores, todo teogênito possui um item que o lembra de sua vida pré divindade, algo que eles carregam consigo como se fosse um segundo coração, e íntimo como um segredo. Relação com Outras Raças: São odiadores dos Malditos, por sua relação clássica de Divindade × Demônio, mas também por que um maldito morto não pode se tornar Teogênito, e perder essa apoteose é a maior vergonha para um.
- **Variações** — Teogênitos não possuem variações de sub raça.
- **Resumo no arquivo**: Raça Média/Alta. Uma raça que atingiu um estágio superior de existência por evolução, engenharia genética, tecnologia avançada ou integração com uma inteligência cósmica. Nem mesmo seus próprios descendentes tem um nascimento, sequer uma gestação. São criados a partir de tecnologia do plano espiritual, e um corpo morto.

### Hadozee
- **Biologia e RolePlay** — Expectativa de Vida: 70 Anos. Maturidade: 18 anos. Reprodução: Sexuada. 1 Criança por vez. Curiosidades: Hadozee's possuem polegares opositores nos pés, além de uma flexibilidade incrível, o que os permite segurar objetos e manusear ferramentas com os pés. Uma membrana que se prende em seus punhos e seu pés os permitem planar. Seus pelos geram uma estática com o mínimo atrito, o que fez constantemente seus pelos ficarem arrepiados.
- **Características Raciais** — *Perícia Marcial*: Possuem perícias em armas Leves, médias, arcos, bestas, armaduras leves e escudos. *Perícia Racial*: Possuem +1 em testes de Prestidigitação. *Queda Lenta*: Recebem apenas 1/2 de danos de queda. *Manuseio Canhoto*: Seus pés podem atacar e segurar armas desde que sejam leves ou de 1 mão.
- **Cultura e Origem** — Origem: Sua origem é nebulosa, o que se tem é que em seu local de origem, alguns desordeiros de uma tribo de humanos que viviam no deserto, migraram para uma floresta, passando a viver lá por eras e eras. Lá que essa raça se originou, mas não se sabe se vieram dessa tribo, se são apenas descendentes ou uma raça completamente alheia a essa informação. Costumes: Hadozee são ótimos inventores e trabalhadores manuais, vivem confeccionando roupas, bonecos, abrigos, e bugigangas. Relação com Outras Raças: São extremamente colaborativos com o povo da floresta, mas seu instinto desordeiro faz com que sejam vistos como "Um Primo chato que por acaso é seu vizinho".
- **Variações** — Hadozze não possuem variações de sub raças.
- **Resumo no arquivo**: Raça Média. Humanóides com traços mais primitivos. Seus pés possuem polegares e podem ser usados como mãos. Tem pelos mais proeminentes, e membranas ligadas nas mãos até os pés, que podem ser usadas para planar.

### Dracaryan
- **Biologia e RolePlay** — Expectativa de Vida: 150 Anos. Maturidade: 20 anos. Reprodução: Sexuada. 3 Crianças por vez. Curiosidades: Dracaryans geram ovos em seu vente durante a gestação, esse ovo não é posto até o fim do ciclo de gestação, aonde ele é posto para que a criança nasça rompendo a casca. Embora nasçam de ovos, Dracaryans ainda são mamíferos. Sua genética é extremamente afiada, então se você é um Dracaryan azul, com certeza seu pai ou sua mãe também era azul, e seu vô ou vó com certeza era azul.
- **Características Raciais** — *Baforada Elemental*: Disparam uma baforada elemental a 5m de distância que aplica dano elemental igual 1d8. Aumenta 1d8 a cada 5 níveis de personagem. Podem disparar 1 vez por turno. Podem escolher entre Fogo, Gelo, Raio, Veneno, Ácido, Lama e Radiante. Não pode trocar o elemento. *Resiliência Draconica*: Possuem resistência a seu Elemento nativo. *Vôo Celeste (Lvl 10)*: Dracaryans mais bem treinados podem condensar seu elemento em asas que os permitem conquistar os céus. Podem voar com um deslocamento igual seu deslocamento terrestre.
- **Cultura e Origem** — Origem: Dracaryans são descendentes dos dragões ancestrais com outras raças. São feitos de pura energia Elemental dos dragões, escamas, e carne "humanoide". Costumes: São majoritariamente solitários. Costumam viajar bastante mas não se consideram nômades, pois tem uma casa fixa embora vite-as poucas vezes no ano. Relação com Outras Raças: Possuem uma relação de Parceria com anões pois usam de sua afinidade elemental para facilitar o processo de mineração e forja.
- **Variações** — *Cromáticos*: Suas cores são foscas e variam entre Vermelho, Verde, Azul, Preto e Branco. *Metálicos*: Suas cores são metálicas, variam entre Latão, Bronze, Cobre, Prata e Ouro. *Gemas*: Suas cores são brilhantes e variam entre Ametista, Cristal, Esmeralda, Safira e Topázio.
- **Resumo no arquivo**: Raça Alta. Meio dragões sem asas, possuem um descendente draconico, seu corpo possui aparência reptiliana com escamas por todo corpo, uma cauda longa e chifres na cabeça. Possuem afinidade elemental e podem disparar uma baforada.

### Híbridos
Você escolhe duas raças, uma como ficha, e a outra como lore. Você só pode usar as características da ficha de 1 raça, mas a aparência pode transitar por onde você quiser. Como ser um humano com escamas, ou um Elfo com casco de tartaruga. Raças que já são híbridas não podem ser escolhidas.

---

## 14. Classes (Classes, 02/12/2026–04/12/2026)

Cada classe representa um arquétipo específico em combate, social ou econômico. Pesquise "/Nome Da Classe" para acessar a trilha de evolução de sua classe.

### Lista das 30 classes
- **Guerreiro**: Focado no combate direto, domínio de armas e versatilidade marcial. Ideal para quem deseja adaptar suas técnicas a diferentes adversários e situações de batalha.
- **Mago**: Focado no domínio técnico da magia, utilizando magias para causar dano, controlar o campo de batalha e superar obstáculos. Exige planejamento e gestão eficiente de recursos.
- **Ladino**: Focado em furtividade, precisão e exploração de vulnerabilidades. Ideal para quem prefere agir com astúcia, preparar emboscadas e obter vantagens antes ou durante um confronto.
- **Paladino**: Focado na proteção de aliados e no combate sustentado, combinando resistência, capacidades marciais e poderes sagrados. Ideal para quem deseja liderar a linha de frente e proteger o grupo.
- **Clérigo**: Focado em suporte, recuperação e proteção por meio de poderes divinos. Ideal para manter aliados ativos, remover condições prejudiciais e combater ameaças sobrenaturais.
- **Druida**: Focado na adaptação, controle de terreno e utilização de poderes naturais. Ideal para quem deseja alterar as condições do combate, auxiliar aliados e explorar diferentes formas de enfrentar problemas.
- **Bárbaro**: Focado em agressividade, resistência e pressão ofensiva constante. Ideal para quem prefere confrontar ameaças diretamente, suportar grandes quantidades de dano e dominar combates prolongados.
- **Feiticeiro**: Focado na manifestação e especialização de poderes mágicos inatos. Ideal para quem deseja desenvolver um estilo de combate próprio, explorando habilidades sobrenaturais de maneira expressiva e intensa.
- **Bruxo**: Focado em poderes sobrenaturais obtidos por pactos, maldições ou fontes obscuras. Ideal para quem deseja enfraquecer adversários, aplicar efeitos persistentes e conquistar vantagens por meios pouco convencionais.
- **Pugilista**: Focado no combate desarmado, combinando golpes, movimentação e artes marciais. Ideal para quem deseja dominar o combate próximo por meio de sequências de ataques, contra-ataques e pressão constante.
- **Invocador**: Focado em convocar criaturas, entidades ou construções para lutar ao seu lado. Ideal para quem deseja controlar múltiplas ameaças, dividir a atenção dos inimigos e desenvolver estratégias baseadas em suas invocações.
- **Bardo**: Focado em suporte versátil, influência social e manipulação do ritmo dos confrontos. Ideal para quem deseja fortalecer aliados, prejudicar adversários e resolver situações por meio de habilidades variadas.
- **Atirador**: Focado no combate à distância, precisão e eliminação de alvos prioritários. Ideal para quem prefere manter uma posição segura, explorar pontos vulneráveis e causar grandes danos antes que os inimigos se aproximem.
- **Dobrador**: Focado na manipulação de elementos ou forças específicas para atacar, defender e controlar o ambiente. Ideal para quem deseja transformar o terreno em uma vantagem e alternar entre diferentes aplicações de um mesmo poder.
- **Forjador**: Focado na criação, aprimoramento e manutenção de equipamentos, armas e armaduras. Ideal para quem deseja contribuir por meio da preparação, desenvolver recursos especializados e fornecer vantagens materiais ao grupo.
- **Cozinheiro**: Focado na preparação de alimentos capazes de conceder benefícios, recuperar recursos e melhorar o desempenho dos aliados. Ideal para quem deseja fortalecer o grupo por meio da preparação e do gerenciamento de suprimentos.
- **Marinheiro**: Focado na navegação, sobrevivência em ambientes aquáticos e operação de embarcações. Ideal para quem deseja dominar viagens marítimas, lidar com perigos do oceano e contribuir em confrontos realizados a bordo.
- **Doutor**: Focado no diagnóstico, tratamento e recuperação de ferimentos e condições físicas em diversas áreas da saúde. Ideal para quem deseja preservar vidas, estabilizar aliados e utilizar conhecimento médico para superar limitações do corpo e mente.
- **Sábio**: Focado no conhecimento, investigação e compreensão de fenômenos complexos. Ideal para quem deseja identificar fraquezas, decifrar mistérios e encontrar soluções por meio da análise e da sabedoria.
- **Shinobi**: Focado em infiltração, espionagem, sabotagem e eliminação silenciosa de alvos. Ideal para quem prefere evitar confrontos diretos, manipular as condições da missão e agir sem ser percebido.
- **Aventureiro**: Focado no desenvolvimento de sua história, o clássico protagonista. Ideal para quem deseja atuar em diferentes situações, descobrir oportunidades e desenvolver soluções práticas diante do desconhecido.
- **Escriba**: Focado no registro, interpretação e produção de informações, documentos e conhecimentos escritos. Ideal para quem deseja decifrar textos, preservar descobertas, falsificar registros ou utilizar a escrita como ferramenta estratégica.
- **Caçador**: Focado no rastreamento, preparação de armadilhas e exploração das fraquezas de criaturas ou pessoas específicas. Ideal para quem deseja perseguir alvos, sobreviver em ambientes hostis e controlar as condições de uma caçada.
- **Espadachim Mágico**: Focado na combinação de técnicas com espada e habilidades mágicas. Ideal para quem deseja alternar entre ataques físicos e magias, potencializando golpes e mantendo versatilidade no combate próximo.
- **Atleta**: Focado no aprimoramento físico, mobilidade e superação de limites corporais. Ideal para quem deseja explorar velocidade, resistência, saltos e capacidades físicas excepcionais tanto em combate quanto em desafios ambientais.
- **Construtor**: Focado na criação de estruturas, mecanismos e soluções funcionais. Ideal para quem deseja preparar defesas, construir ferramentas, improvisar obstáculos e transformar recursos disponíveis em vantagens práticas.
- **Herbalista**: Focado no conhecimento e preparo de plantas, extratos e compostos naturais. Ideal para quem deseja produzir remédios, venenos e preparados especiais, utilizando recursos encontrados no ambiente.
- **Diplomata**: Focado na negociação, persuasão e administração de conflitos sociais. Ideal para quem deseja conquistar aliados, estabelecer acordos e resolver disputas sem depender da força.
- **Mercenário**: Focado na eficiência profissional em combate, execução de contratos e adaptação a diferentes missões. Ideal para quem deseja atuar conforme os objetivos da operação, utilizando experiência prática e pragmatismo para sobreviver e cumprir trabalhos.
- **Xamã**: Focado na interação com espíritos, forças ancestrais e entidades sobrenaturais. Ideal para quem deseja obter orientação espiritual, realizar rituais e utilizar influências místicas para auxiliar aliados ou afetar adversários.

### Pré-arquétipos por classe
- **Guerreiro**: Armas Grandes. Armas de Duas mãos. Armas Leves.
- **Mago**: Ilusão. Necromancia. Transmutação. Abjuração. Adivinhação. Evocação. Invocação. Encantamento.
- **Ladino**: Ladrão. Assassino. Trapaceiro.
- **Paladino**: Ordem da Paz. Ordem da Guerra. Ordem da Lei.
- **Clérigo**: Deus da morte. Deus da fertilidade. Deus pagão. Deus da luz.
- **Druida**: Fase da lua. Fase da terra. Fase titã. Fase do mar.
- **Bárbaro**: Bárbaro Bestial. Berserker. Behemoth.
- **Feiticeiro**: Feitiçaria das trevas. Hemomante. Linhagem Sagrada.
- **Bruxo**: Pacto inferior. Pacto Ancestral. Pacto Celestial. Pacto extraplanar.
- **Pugilista**: Boxe. Grappling. Muai Thay. Desleal.
- **Invocador**: Monstro. Dragão. Limo. Construto. Golem.
- **Bardo**: Dançarino. Músico. Pop star.
- **Atirador**: Arqueiro. Bucaneiro. Besteiro.
- **Dobrador**: Marcial. Bastião. Conjurador.
- **Forjador**: Alquimista. Ferreiro. Runomante.
- **Cozinheiro**: Monstro. Dragão. Limo. Vegetariano. Cozinheiro Infernal.
- **Marinheiro**: Almirante. Pirata. Pescador. Capitão.
- **Doutor**: Médico. Cirurgião. Personal Trainer. Psicologo.
- **Sábio**: Astrônomo. Acadêmico. Cético. Professor.
- **Shinobi**: Ronin. Ninja. Samurai.
- **Aventureiro**: Ação. Comédia. Terror. Drama.
- **Escriba**: Catalogador. Bibliotecário. Carteiro. Historiador.
- **Caçador**: Monstro. Dragão. Limo. Aberração. Gigante.
- **Espadachim Mágico**: Mestre Espadachim. Carrasco Mágico. Magicista.
- **Atleta**: Corredor. Powerlifter. Escalador. Nadador.
- **Construtor**: Mestre de Obras. Engenheiro Balístico. Maquinista.
- **Herbalista**: Pestilento. Erbal. Dríade.
- **Diplomata**: Advogado. Delegado. Detetive.
- **Mercenário**: Caçador de Recompensa. Matador. Subornador.
- **Xamã**: Guerreiro Totemico. Guia Espiritual. Guarda Florestal.

> **Pendente / a confirmar:** Cozinheiro, Invocador e Caçador repetem os mesmos pré-arquétipos (Monstro / Dragão / Limo) no original — mantido como está.

### Modelo de trilha de classe (template vazio)
Nome. Periciais Marciais. Perícias. Mecânica. Trilha de Classe: Nível 1 a Nível 20. Trilha de Sub Classe: 3 sub-classes, cada uma com Nvl 3, 6, 9, 12, 15 e 18.

### Guerreiro (única classe com trilha detalhada)
- **Periciais Marciais**: Armas Simples. Armadura Leve, Média e Pesada. Escudos.
- **Perícias**: +1 em Atletismo ou Potencia Física.
- **Mecânica**: *Superioridade Marcial*: Ao longo da trilha ganha pontos de Superioridade Marcial. Esse pontos são D6 que podem ser usadas para diferentes funções ao longo do jogo, e recarregam ao fim da "Run".
- **Trilha de Classe**:
  - **Nivel 1**: *Superioridade*: Ganha 2 pontos de Superioridade. Pode usa-los para adicionar 1d6 a sua rolagem de dano ou ataque.
  - **Nivel 2**: *Determinado*: Pode dar +1 ataque por turno, no limite por turno de ações.
  - **Nivel 3**: *Recursos Armamentistas*: Nesse nível o guerreiro pode escolher sua subclasse, baseada em estilos de combate e armas.
  - **Nivel 4**: **Pendente / a confirmar** — vazio no original ("...").
  - **Nivel 5**: *Superioridade*: Ganha +2 pontos de Superioridade Marcial.
  - **Nivel 6**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 7**: *Habilidoso*: Ganha +1 habilidade da lista de *Habilidades* Desde que não seja "Aprimorar Atributos".
  - **Nivel 8**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 9**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 10**: *Obcecado*: Pode dar +1 ataque por turno, no limite por turno de ações.
  - **Nivel 11**: *Superioridade*: Ganha +2 pontos de Superioridade Marcial. Pode usa-los para reduzir um dano recebido.
  - **Nivel 12**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 13**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 14**: *Motivação*: Pode usar seus pontos de Superioridade para conceder uma "sobrevida" a seu personagem 1× por combate.
  - **Nivel 15**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 16**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 17**: *Disciplinado*: Pode dar +1 ataque por turno, no limite por turno de ações.
  - **Nivel 18**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 19**: **Pendente / a confirmar** — vazio no original.
  - **Nivel 20**: *Superioridade*: Ganha +4 pontos de Superioridade.
- **Trilha de Sub Classe**:
  - **Guerreiro de duas Mãos**: Nvl 3 — Ganha a Perícia Marcial com Armas de Duas mãos. Nvl 6 — *Foco Ambidestro*: Ao focar as duas mãos em um único ataque potencializado, garante vantagem no ataque. (Gasta 2 ações por 1 ataque). Nvl 9 — *Extenso*: Aumenta a distância do alcance corpo a corpo em 1m. Nvl 12 — **Pendente** (vazio no original). Nvl 15 — *Feixe Tectônico*: Salta e acerta o chão com sua arma. Todos no seu alcance corpo a corpo e em uma linha reta de 5m na direção do golpe, recebem o dano normal do ataque +1d10. 1 Uso por turno. Nvl 18 — *Força Sobrehumana*: Usa 100% da força de seus dois braços para segurar uma arma, aplicando o modificador de força 2× ao dano. (Se a arma usar força para dano).
  - **Duelista**: Nvl 3 — Ganha a perícia Marcial com Armas de 1 mão. Nvl 6 — *Estilo de Luta*: Escolhe um estilo de luta Baseado no uso de armas de 1 mão. *Mão Livre*: Usa uma arma de 1 mão e deixa a outra mão livre. *Duas Armas*: Usa duas arma de 1 mão, 1 em cada mão. Nvl 9 — *Duas Armas* - *Golpe em X*: Ao atacar usando duas armas de 1 mão, uma em cada mão, você pode adicionar o bônus da rolagem de ataque 2 ×. *Mão livre* - *Manobra Ágil*: Ao receber um golpe usando uma arma de 1 mão e nada na outra mão, use um ponto de Superioridade e aplique o valor na sua P.D para aquele ataque. Nvl 12 — *Código de Honra*: Ao enfrentar um oponente no 1v1 ambos ganham vantagem em todos seus ataques. Nvl 15 e 18 — **Pendente** (vazios no original).
  - **Esgrimista**: Nvl 3 — Ganha a Perícia Marcial com Armas leves. Nvl 6 — *Precisão*: Sacrifica Metade do seu deslocamento para ganhar um bônus de +5 na rolagem de ataque. 1 Uso por turno. Nvl 9 — **Pendente** (vazio no original). Nvl 12 — *Vantagem Crítica*: Ao acertar golepes críticos recupera 1 ponto de Superioridade. Nvl 15 e 18 — **Pendente** (vazios no original).
  - **Cavaleiro**: Nvl 3 — Ganha nativamente a habilidade *Combate montado* da lista de Habilidades. Nvl 6 — *Galope*: Usa seus pontos de Superioridade para aumentar o "Deslocamento" de sua Montaria naquele turno. Nvl 9 — *Altaneiro*: Ao atacar criaturas mais baixas que sua montaria enquanto montado, adicione 1d8 ao dano. Nvl 12 — *Grande Amigo*: Sua montaria pode receber danos por você e vice e versa. 1× por turno. Caso ela receba um dano crítico você cai automaticamente de cima dela, e perde todo seu deslocamento. Nvl 15 — **Pendente** (vazio no original). Nvl 18 — *Rédea amiga*: Sua montaria pode girar testes de resistência por você, mas sem bônus algum. Caso o resultado seja melhor que o seu pode usá-lo no lugar.
  - **General**: Nvl 3 — *Táticas de Batalha*: Pode usar seus pontos de Superioridade para instruir aliados, aplicando vantagens nos testes de ataque deles também. Nvl 6 — *Mestre de Guerrilha*: Usa seus pontos de Superioridade para aplicar punições a rolagens de ataque inimigas. Nvl 9, 12 e 15 — **Pendente** (vazios no original). Nvl 18 — *Mestre de Batalha*: +1 Ponto de Superioridade Marcial por ganho (Nível 1, 5, 11 e 20).
  - **Pendente / a confirmar:** as subclasses detalhadas do Guerreiro (Duas Mãos, Duelista, Esgrimista, Cavaleiro, General) não correspondem aos pré-arquétipos listados para o Guerreiro (Armas Grandes, Armas de Duas mãos, Armas Leves). O modelo de trilha prevê 3 subclasses; o Guerreiro tem 5.

---

## 15. Progressão (Lore, Ficha e Criação, 29/11/2026)

Os níveis e o xp necessário para cada nível está descrito aqui. Assim como suas recompensas generalizadas.

O progresso de níveis está diretamente atrelado com as classes. Então certos bônus só serão atingidos ao upar X níveis com uma classe.
> "Nível de Personagem ≠ Nível de Classe"

| Nível | Título | XP | Recompensa |
|---|---|---|---|
| 1 | Base | 0xp | — |
| 2 | Camponês esforçado | 300xp | 1 Habilidade |
| 3 | Aventureiro Iniciado | 500xp | — |
| 4 | Prodígio | 800xp | 1 P.P; 1 Habilidade |
| 5 | O começo do destaque. | 1.000xp | — |
| 6 | Soldado Médio | 1.500xp | 1 Habilidade |
| 7 | Soldado Veterano | 2.000xp | — |
| 8 | Guarda Real | 3.000xp | 1 P.P; 1 Habilidade |
| 9 | O início do Herói | 4.000 xp | — |
| 10 | Ponto de aposento | 8.000xp | 1 Habilidade |
| 11 | Fim da Zona de conforto | 10.000xp | — |
| 12 | O Auge | 15.000xp | 1 Habilidade; 1 P.P |
| 13 | Dragão Maior | 20.000xp | — |
| 14 | Matador de Dragões | 20.000xp | 1 Habilidade |
| 15 | Líder de guerra | 25.000xp | — |
| 16 | Imperador | 25.000xp | 1 P.P; 1 Habilidade |
| 17 | Lenda viva | 30.000xp | — |
| 18 | Dragão Ancião | 30.000xp | 1 Habilidade |
| 19 | Arauto divino | 30.000xp | — |
| 20 | Divindade Menor | 30.000xp | 1 Habilidade; 1 P.P |

Lembrando que recompensas específicas acontecem dentro da tabela de UP de cada classe. Então acesse a progressão de tua classe para verificar as especificidades.

As comparações de nível em cada um são meramente analogias. Não quer dizer que não exista um Dragão de nível maior ou menor, ou que um nível baixo não possa se tornar um Arauto divino.
> Padrão ≠ Totalidade

**Resolvido em 05/12/2026:** o XP repetido é intencional (13 e 14: 20.000xp; 15 e 16: 25.000xp; 17, 18, 19 e 20: 30.000xp).

---

## 16. Antecedentes — Sistema ODA (Lore, Ficha e Criação, 29/11/2026)

Seu passado carrega uma história, sua história cria experiência. Antecedentes recompensam seu personagem por tudo que ele passou nos bastidores.

### Antecedentes Neutros
- **Novato**: Você está aprendendo tudo sobre esse mundo, começando a vida agora. > +15% ganho de XP.
- **Andarilho**: Você vagou por aí a vida toda e não é agora que irá parar. Ou talvez tenha achado um rumo. > +5 Slots de Inventário.
- **Órfão**: Você perdeu seus pai, mãe, ou alguma figura muito importante, isso talvez mova mais sua vida que suas próprias pernas. Só deve escolher bem o caminho. > 1 Item único (Herança) de nível baixo.
- **Sem teto**: Você não tem um lar, não tem para onde voltar nem para onde ir. Pode ter sido expulso da própria casa, ou abdicou de tudo para viver por seus princípios. > +1 Sobrevivência.

### Antecedentes Negativos
- **Arruaceiro**: Você viveu nas ruas entre a maldade do homem e a falsidade dos deuses. Você sabe como se virar, mas essas cicatrizes cobram caro. > +1 Intuição.
- **Criminoso**: Você tem um passado sombrio, mas talvez tenha saída. > +1 Prestidigitação.
- **Vingativo**: O carvão que esquenta sua fornalha são as ações que os outros fizeram para ti. Uma faca de dois gumes. > +1 Intimidação.
- **Endividado**: Você perdeu uma aposta, ou ficou em débito eterno com alguém. É importante que pague ou saiba se esconder. > +1 Manipulação.
- **Amaldiçoado**: Você é de uma linhagem amaldiçoada, ou recebeu um mau agouro de alguém. > Recebe 1 Maldição do sistema de "Maldições e Bençãos".

### Antecedentes Positivos
- **Herói**: Você é conhecido por seu povo, um herói local. O suficiente para contarem histórias de vocês, mas não o bastante para sair do vilarejo. > +1 Intuição.
- **Guarda**: Você serviu a lei e uma causa muito maior do que poderia imaginar. Essa lealdade pode lhe levar a algum lugar, ou não. > +1 Potência Física.
- **Trabalhador**: Suas mãos estão calejadas, você serve um propósito e martela a favor dele todo dia, talvez queira fugir dessa vida, ou talvez queria cumprir seu papel por mais um tempo. > +1 Energia.
- **Ambicioso**: Você tem grandes objetivos, ou talvez só uma vontade infindável de se tornar alguém. > +1 Persuasão.
- **Abençoado**: Você é um sortudo recompensado, ou recebeu uma benção de alguém. > Recebe 1 Benção do sistema de "Maldições e Bençãos".

### Antecedentes Únicos
Crie um um passado e uma história que não se encaixe em nenhum dos anteriores.

Obs: Pode colocar apenas o título e descrição do antecedente na ficha, ou contar sua história, e o ADM responsável dirá em qual antecedente ela se encaixa.

> **Pendente / a confirmar:** o que significam as letras ODA (Origem / Destino / Antepassado) na prática — o arquivo traz só a lista de antecedentes, sem explicar como Origem, Destino e Antepassado se combinam na ficha. Também falta o sistema de Bençãos e Maldições referenciado por Amaldiçoado e Abençoado.

---

## 17. O que falta / próximos passos

Com base no que está incompleto ou ausente nos 7 arquivos:

### Magias (em desenvolvimento — prioridade declarada pelo usuário)
- [x] Necrótico — DEFINITIVO em 05/12/2026, com 18 magias (9 de nv 1, 1 de cada nv 2-10).
- [x] Aquático — DEFINITIVO em 05/12/2026, com 17 magias (5 de nv 1, 2 de nv 2, 1 de nv 3, 2 de nv 4, 2 de nv 5, 1 de cada nv 6-10).
- [x] Terrestre — DEFINITIVO em 05/12/2026, com 16 magias (5 de nv 1, 2 de nv 2, 1 de nv 3, 2 de nv 4, 2 de nv 5, 1 de cada nv 6-8 e 10; nv 9 vazio de propósito).
- [x] Vento — DEFINITIVO em 05/12/2026, com 16 magias (4 de nv 1, 2 de nv 2, 2 de nv 3, 2 de nv 4, 2 de nv 5, 1 de cada nv 6-8 e 10; nv 9 vazio de propósito).
- [x] Planta — DEFINITIVO em 05/12/2026, com 16 magias (4 de nv 1, 2 de nv 2, 2 de nv 3, 2 de nv 4, 2 de nv 5, 1 de cada nv 6-8 e 10; nv 9 vazio de propósito).
- [x] Energia — DEFINITIVO em 05/12/2026, com 13 magias (4 de nv 1, 1 de cada nv 2-10).
- [x] Invocação — DEFINITIVO em 06/12/2026, com 17 magias (3 de nv 1, 2 de nv 2, 3 de nv 3, 2 de nv 4, 2 de nv 5, 3 de nv 6, 1 de nv 8, 1 de nv 10; nv 7 e 9 vazios de propósito). Entrou Invocar Alimento (nv 3); Limo Ácido cresce +1 categoria de tamanho por 3 níveis. Revisão em 07/12/2026: entrou Clivar (nv 6); Dragão de Pedra saiu e entrou Êxtase de Cortes (nv 10).
- [x] Transmutação — DEFINITIVO em 06/12/2026, com 15 magias (3 de nv 1, 2 de nv 2, 1 de nv 3, 2 de nv 4, 2 de nv 5, 1 de nv 6, 2 de nv 8, 2 de nv 10; nv 7 e 9 vazios de propósito). Regeneração só recupera HP zerado (+10 HP por nível); entrou Parar o tempo (nv 10); Metamorfose renomeada para Metamorfose Real.
- [x] Adivinhação — DEFINITIVO em 06/12/2026, com 18 magias (3 de nv 1, 3 de nv 2, 2 de nv 3, 2 de nv 4, 2 de nv 5, 2 de nv 6, 2 de nv 8, 1 de nv 9, 1 de nv 10; nv 7 vazio de propósito). Foco em Detecção; entraram Detectar Magia (nv 2) e Sexto Sentido (nv 9, Ritual); Visão do Futuro garante o resultado contado.
- [x] Encantamento — DEFINITIVO em 07/12/2026, com 16 magias (3 de nv 1, 2 de nv 2, 2 de nv 3, 2 de nv 4, 2 de nv 5, 2 de nv 6, 2 de nv 8, 1 de nv 10; nv 7 e 9 vazios de propósito). Foco em manipular memórias; Sono mantido junto com o Pólen do Sono; Dominação Total com controle por 1 turno.
- [x] Cura — DEFINITIVO em 07/12/2026, com 13 magias (3 de nv 1, 2 de nv 2, 2 de nv 4, 1 de nv 5, 1 de nv 6, 2 de nv 8, 1 de nv 9, 1 de nv 10; nv 3 e 7 vazios de propósito). Onda de Cura com pontos para distribuir; entraram Cura Massiva (nv 8, 700 pontos em 100m) e Cura (nv 9, 70 de HP); Ressurreição só até 1 semana de morte.
- [x] Contundente, Cortante e Perfurante — EXCLUÍDAS do Spam por decisão do usuário em 05/12/2026; dano contundente, cortante e perfurante fica apenas nas outras categorias, sem lista própria. A proposta de Contundente (5 magias) foi descartada e não entrou no catálogo.
- [ ] Dar nome à magia de Gelo nível 5 ("Devolve um golpe com uma espetada de gelo...").
- [ ] Dar descrição a "Raio Ardente" (Fogo, nível 1 — Descrição vazia no original).
- [ ] Decidir o que fazer com "Míssel mágico" (exemplo do Sistema de Magia, sem entrada no catálogo).
- [ ] Confirmar valores que destoam do padrão: "Raio em cadeia" (nível 3, 10d8), "Sol Cruel" (+9d10 por nível), "Relâmpago" (16D6 no nível 6).
- [ ] Confirmar "pontos de estética" em "Estática" (provável erro de digitação para "estática").

### Classes (próximo passo declarado pelo usuário)
- [ ] Escrever as trilhas de classe (níveis 1–20) e de subclasse (Nvl 3, 6, 9, 12, 15, 18) das outras 29 classes — hoje só o Guerreiro tem trilha, e parcial.
- [ ] Completar os níveis vazios da trilha do Guerreiro (4, 6, 8, 9, 12, 13, 15, 16, 18, 19) e das subclasses Duelista (15, 18), Esgrimista (9, 15, 18), Cavaleiro (15) e General (9, 12, 15).
- [x] Pré-arquétipos do Guerreiro × subclasses — resolvido: a lista de pré-arquétipos é só um guia para não se perder/repetir arquétipos entre classes, não é a versão final (05/12/2026).
- [ ] Definir os Espaços de Magia de cada classe (quantas magias pode aprender e de quais tipos por nível).
- [ ] Confirmar a repetição de pré-arquétipos Monstro / Dragão / Limo em Invocador, Cozinheiro e Caçador.

### Sistemas citados mas não detalhados
- [ ] Sistema de Bençãos e Maldições (citado no Guia e nos Antecedentes Amaldiçoado/Abençoado; Teogênitos ganham "1 benção inicial" sem lista de bençãos).
- [x] Sistema de Talentos — resolvido em 05/12/2026: Talentos = Perícias.
- [ ] Lore do mundo: o grupo "Lore, Ficha e Criação" só contém Progressão e Antecedentes — não há lore de mundo, mapa, deuses, facções ou linha do tempo.
- [ ] Modelo de ficha de personagem: não há ficha-modelo nos arquivos (só referências a "ficha enviada em um Save").
- [x] "Safe Point" = Short Save (resolvido em 05/12/2026). "Modificador de conjuração" = CAR/SAB/INT conforme a classe; "nível de classe mágica" = nível da trilha da classe (resolvido em 05/12/2026).
- [x] Padronizar PD × PA — tudo é P.D (corrigido no documento-mestre e nos grupos do WhatsApp em 05/12/2026).
- [x] Fórmula do modificador de atributo — resolvida em 05/12/2026: removido o "multiplica por 2"; resultado negativo não divide por 2. Ex.: atributo 8 → modificador -2.
- [x] Tabela de XP com valores repetidos (13/14, 15/16, 17–20) — confirmado intencional em 05/12/2026.
- [x] Raridade acima de Lendária — existe, mas é secreta até desbloquearem (confirmado em 05/12/2026, sem revelar o nome).
- [ ] Explicar o ODA na prática (como Origem, Destino e Antepassado se combinam).

### Decisões de nomenclatura / consistência
- [x] "Atleta" e "Sábio" existem como Habilidade e como Classe — confirmado: mesmo nome, coisas distintas (05/12/2026).
- [x] "Mestre Marcial" (habilidade) × Superioridade Marcial — confirmado: é a mesma mecânica do Guerreiro; a habilidade só dá acesso a ela (05/12/2026).
- [ ] Revisar erros de digitação preservados neste documento (ex.: "dominiancia", "mutiplicasse", "golepes", "estética" em Estática) — corrigir só com aprovação do usuário.

# Requisitos do Produto: Casos de Uso

Sumário:

1. [Acesso ao Sistema](#UC001)
2. [Tela de Acesso: Nacional](#UC002)
3. [Tela de Acesso: Regional](#UC003)
4. [Tela de Acesso: Estadual](#UC004)
5. [Painel de Dados](#UC005)
6. [Painel de Comparação](#UC006)
7. [Painel de Comparação: Nacional](#UC007)
8. [Painel de Comparação: Regional](#UC008)
9. [Painel de Comparação: Estadual](#UC010)
10. [Painel de Comparação: Escolar](#UC009)

***

## Casos de Uso

Casos de uso são formas de descrever requisitos do sistema da perspectiva do produto, tendo como público-alvo os líderes técnicos e desenvolvedores do projeto. Toda caso de uso é identificada com o prefixo **U** seguido por um identificador numérico.

***

### Acesso ao Sistema

Os casos de uso dessa subseção são relacionadas com o acesso ao sistema pelos usuários.


#### <a name="UC001"></a> [UC001] Acesso ao Sistema
**Ator**: Usuário

**Pré-condições**: (1) Devem existir dados disponíveis no sistema; (2) O sistema ainda não foi acessado através de um identificador.

**Pós-condições**: Acesso ao sistema garantido com a escola escolhida.

**Requisitos atendidos**: H001, H014—H016.

**Fluxo Principal**
1. O usuário acessa a tela de acesso do sistema. **[FA05]**
2. [[UC002] Tela de Acesso: Nacional](#UC002); **[FA01] [FA02] [FA05]**
3. O usuário insere uma identificação da escola (Código INEP ou Nome) e tenta acessar o sistema; **[FA05] [FE01] [FE02] [FE03]**
4. O sistema abre o painel de dados sobre a escola;
**Fluxos Alternativos**
* [FA01] Exibir dados Regionais e voltar para os Nacionais
  1. O usuário seleciona uma região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul);
  2. [[UC003] Tela de Acesso: Regional](#UC003);
  3. O usuário desmarca a região selecionada;
  4. O sistema retorna ao passo 2. do Fluxo Principal;

* [FA02] Exibir dados Regionais
  1. O usuário seleciona uma região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul);
  2. [[UC003] Tela de Acesso: Regional](#UC003);
  3. O sistema retorna ao passo 3. do Fluxo Principal;

* [FA03] Exibir dados Estaduais e voltar para os Nacionais
  1. O usuário seleciona um estado (uma das 27 UFs);
  2. [[UC004] Tela de Acesso: Estadual](#UC004);
  3. O usuário desmarca o estado selecionada;
  4. O sistema retorna ao passo 2. do Fluxo Principal;

* [FA04] Exibir dados Estaduais
  1. O usuário seleciona um estado (uma das 27 UFs);
  2. [[UC004] Tela de Acesso: Estadual](#UC004);
  3. O sistema retorna ao passo 3. do Fluxo Principal;

* [FA05] Fechar a aplicação
  1. O usuário fecha a página da aplicação;
  2. O sistema limpa/descarta as informações inseridas pelo usuário;

**Fluxos de Exceção**
* [FE01] Código INEP Inválido
  1. O sistema informa ao usuário que o código INEP é inválido (um código válido possui 8 caracteres numéricos);
  2. O sistema retorna ao passo 1. do Fluxo Principal;
* [FE02] Escola não Encontrada
  1. O sistema informa que não foi possível encontrar uma escola com essa identificação;
  2. O sistema retorna ao passo 1. do Fluxo Principal;
* [FE03] Escola não abrange o Ensino Fundamental
  1. O sistema informa que não é possível exibir escolas que não abrangem o ensino fundamental;
  2. O sistema retorna ao passo 1. do Fluxo Principal;

#### <a name="UC002"></a> [UC002] Tela de Acesso: Nacional
**Ator**: Usuário

**Pré-condições**: (1) O usuário acessa a tela de acesso; (2) Devem existir dados da educação brasileira disponíveis no sistema.

**Pós-condições**:  O sistema exibe dados gerais da educação brasileira a nível nacional.

**Requisitos atendidos**: H014.

**Fluxo Principal**
1. O sistema exibe a média do Ideb para os diferentes segmentos do _Ensino Fundamental_ a nível nacional;
2. O sistema exibe o _esforço docente médio_ a nível nacional;
3. O sistema exibe a _regularidade docente média_ a nível nacional;
4. O sistema exibe a _distorção idade série média_ a nível nacional;
5. O sistema exibe a _complexidade de gestão escolar média_ a nível nacional;
6. O sistema exibe a _adequação de formação docente média_ a nível nacional;

**Fluxos Alternativos**
N/A

**Fluxos de Exceção**
N/A

#### <a name="UC003"></a> [UC003] Tela de Acesso: Regional
**Ator**: Usuário

**Pré-condições**: (1) O usuário seleciona uma região; (2) Devem existir dados para essa região no sistema.

**Pós-condições**: O sistema exibe dados gerais da educação brasileira para essa região.

**Requisitos atendidos**: H015.

**Fluxo Principal**
1. O usuário selecionou uma região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul);
2. O sistema exibe a média do Ideb para os diferentes segmentos do _Ensino Fundamental_ para essa região;
3. O sistema exibe o _esforço docente médio_ para essa região;
4. O sistema exibe a _regularidade docente média_ para essa região;
5. O sistema exibe a _distorção idade série média_ para essa região;
6. O sistema exibe a _complexidade de gestão escolar média_ para essa região;
7. O sistema exibe a _adequação de formação docente média_ para essa região; [FA01]

**Fluxos Alternativos**
* [FA01] Selecionar outra região
  1. O usuário seleciona uma nova região;
  2. O sistema retorna ao passo 2. do Fluxo Principal;

**Fluxos de Exceção**
N/A

#### <a name="UC004"></a> [UC004] Tela de Acesso: Estadual
**Ator**: Usuário

**Pré-condições**: (1) O usuário seleciona um estado; (2) Devem existir dados para esse estado no sistema.

**Pós-condições**: O sistema exibe dados gerais da educação brasileira para esse estado.

**Requisitos atendidos**: H016.

**Fluxo Principal**
1. O usuário selecionou um estado (uma das 27 UFs);
2. O sistema exibe a média do Ideb para os diferentes segmentos do _Ensino Fundamental_ para esse estado;
3. O sistema exibe o _esforço docente médio_ para esse estado;
4. O sistema exibe a _regularidade docente média_ para esse estado;
5. O sistema exibe a _distorção idade série média_ para esse estado;
6. O sistema exibe a _complexidade de gestão escolar média_ para esse estado;
7. O sistema exibe a _adequação de formação docente média_ para esse estado; [FA01]


**Fluxos Alternativos**
* [FA01] Selecionar outro estado
  1. O usuário seleciona um novo estado;
  2. O sistema retorna ao passo 2. do Fluxo Principal;

**Fluxos de Exceção**
N/A

***

### Painel de Dados

Os casos de uso dessa subseção são relacionadas com o Painel de Dados.

#### <a name="UC005"></a> [UC005] Painel de Dados
**Ator**: Usuário

**Pré-condições**: O usuário acessou o sistema com uma escola presente (cadastrada/disponível) no sistema; O usuário acessou a tela do painel de dados.

**Pós-condições**: Um painel de dados é exibido com informações sobre a escola acessada.

**Requisitos atendidos**: H003—H008.

**Fluxo Principal**
1. O sistema carrega o painel de dados;
2. O sistema as informações gerais sobre a escola (Nome, Código INEP, Endereço e Telefone);
3. O sistema exibe o Ideb dos dois segmentos (se disponíveis) para essa escola no ano mais recente;
4. O sistema exibe a _quantidade de matrículas_ para esse escola no ano mais recente;
5. O sistema exibe a _quantidade de docentes_ para esse escola no ano mais recente;
6. O sistema exibe a _complexidade da gestão_ dessa escola no ano mais recente;
7. O sistema exibe o _esforço docente dessa escola_ no ano mais recente;
8. O sistema exibe a _adequação da formação docente_ dessa escola no ano mais recente;


**Fluxos Alternativos**
N/A

**Fluxos de Exceção**
N/A

***

### Comparação do Ideb

Os casos de uso dessa subseção são relacionadas com a comparação do Ideb.

#### <a name="UC006"></a> [UC006] Painel de Comparação
**Ator**: Usuário

**Pré-condições**: O usuário acessou uma escola presente (cadastrada) no sistema; O usuário acessa a tela de comparações.

**Pós-condições**: Um painel comparativo é exibido com o Ideb da escola escolhida pelo usuário e o(s) Ideb(s) para o nível de comparação escolhido.

**Requisitos atendidos**: H009—H012, H017.

**Fluxo Principal**
1. O usuário acessa a tela de comparações;
2. O usuário seleciona um nível de comparação (nacional, regional, estadual ou escolar);
3. O sistema exibe um painel de comparações para esse nível; [FA01] [FA02] [FA03] [FA04] [FA05]

**Fluxos Alternativos**
* [FA01] Comparação Nacional
  1. Se o usuário selecionou o nível nacional, [Painel de Comparação: Nacional](#UC007);

* [FA02] Comparação Regional
  1. Se o usuário selecionou o nível regional, [Painel de Comparação: Regional](#UC008);

* [FA03] Comparação Estadual
  1. Se o usuário selecionou o nível estadual, [Painel de Comparação: Estadual](#UC010);

* [FA04] Comparação Escolar
  1. Se o usuário selecionou o nível escolar, [Painel de Comparação: Escolar](#UC009);

* [FA05] Comparação Escolar
  1. O usuário seleciona um outro nível de comparação;
  2. O sistema retorna ao passo 3. do Fluxo Principal;

**Fluxos de Exceção**
N/A

#### <a name="UC007"></a> [UC007] Painel de Comparação: Nacional
**Ator**: Usuário

**Pré-condições**: O usuário acessou o painel de comparação a nível nacional.

**Pós-condições**: O sistema realiza um comparativo do Ideb a nível nacional.

**Requisitos atendidos**: H010.

**Fluxo Principal**
1. O sistema exibe a média nacional do Ideb dos Anos Finais para o ano mais recente;
2. O sistema exibe a média nacional do Ideb dos Anos Iniciais para o ano mais recente;
3. O sistema exibe o Ideb dos Anos Finais da escola escolhida para o ano mais recente;
4. O sistema exibe o Ideb dos Anos Iniciais da escola escolhida para o ano mais recente;
5. O sistema calcula e exibe a diferença entre a média nacional e o Ideb da escola para ambos segmentos;

**Fluxos Alternativos**
N/A

**Fluxos de Exceção**
N/A

#### <a name="UC008"></a> [UC008] Painel de Comparação: Regional
**Ator**: Usuário

**Pré-condições**: O usuário acessou o painel de comparação a nível regional.

**Pós-condições**: O sistema exibe um comparativo do Ideb considerando a região selecionada.

**Requisitos atendidos**: H011.

**Fluxo Principal**
1. O usuário seleciona uma região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul);
2. O sistema exibe a média do Ideb dos Anos Finais para essa região no ano mais recente;
3. O sistema exibe a média do Ideb dos Anos Iniciais para essa região no ano mais recente;
4. O sistema exibe o Ideb dos Anos Finais da escola escolhida para o ano mais recente;
5. O sistema exibe o Ideb dos Anos Iniciais da escola escolhida para o ano mais recente;
6. O sistema calcula e exibe a diferença entre a média  regional e o Ideb da escola para ambos segmentos; **[FA01]**


**Fluxos Alternativos**
* [FA01] Selecionar outra região
  1. O usuário seleciona uma nova região;
  2. O sistema retorna ao passo 2. do Fluxo Principal;

**Fluxos de Exceção**
N/A

#### <a name="UC010"></a> [UC010] Painel de Comparação: Estadual
**Ator**: Usuário

**Pré-condições**: O usuário acessou o painel de comparação a nível estadual.

**Pós-condições**: O sistema exibe um comparativo do Ideb considerando o estado selecionado.

**Requisitos atendidos**: H017.

**Fluxo Principal**
1. O usuário seleciona um estado (uma das 27 UFs);
2. O sistema exibe a média do Ideb dos Anos Finais para esse estado no ano mais recente;
3. O sistema exibe a média do Ideb dos Anos Iniciais para esse estado no ano mais recente;
4. O sistema exibe o Ideb dos Anos Finais da escola escolhida para o ano mais recente;
5. O sistema exibe o Ideb dos Anos Iniciais da escola escolhida para o ano mais recente;
6. O sistema calcula e exibe a diferença entre a média estadual e o Ideb da escola para ambos segmentos; **[FA01]**



**Fluxos Alternativos**
* [FA01] Selecionar outro estado
  1. O usuário seleciona um novo estado;
  2. O sistema retorna ao passo 2. do Fluxo Principal;

**Fluxos de Exceção**
N/A

#### <a name="UC009"></a> [UC009] Painel de Comparação: Escolar
**Ator**: Usuário

**Pré-condições**: O usuário acessou o painel de comparação a nível escolar.

**Pós-condições**: O sistema exibe um comparativo do Ideb considerando a escola selecionada, a escola acessada pelo usuário e os filtros escolhidos (nenhum ou mais de um).

**Requisitos atendidos**: H012.

**Fluxo Principal**
1. O sistema exibe um ranking das escolas com maiores Ideb para os Anos Iniciais;
2. O sistema exibe um ranking das escolas com maiores Ideb para os Anos Finais;
3. O sistema exibe os Ideb da escola escolhida pelo usuário;
4. O sistema exibe a quantidade de escolas nos rankings;
5. O sistema exibe a posição da escola do usuário nos respectivos rankings;  **[FA01]**

**Fluxos Alternativos**
* [FA01] Filtrar Escolas
  1. O usuário pode escolher alguns filtros (Código INEP, Região, Estado, Município) para determinar quais escolas compõem o ranking; **[FE01]** **[FE02]**
  2. O sistema retorna ao passo 1. do Fluxo Principal considerando no ranking apenas as escolas que satisfazem os filtros escolhidos e a escola do usuário;

**Fluxos de Exceção**
* [FE01] Código INEP Inválido
  1. O sistema informa ao usuário que o código INEP é inválido (um código válido possui 8 caracteres numéricos);
  2. O sistema retorna ao passo 1. do Fluxo Principal;
* [FE02] Não existem escolas que satisfazem esses filtros
  1. O sistema informa ao usuário que não existem escolas que satisfazem os filtros escolhidos;
  2. O sistema retorna ao passo 1. do Fluxo Principal;


***

_Essa página foi revisada pela última vez em 01/05/2022._
# Requisitos do Cliente: Histórias de Usuário

Sumário:

1. [Acesso ao Sistema](#H001)
2. [Tela de Acesso](#H013)
3. [Tela de Acesso: Nacional](#H014)
4. [Tela de Acesso: Regional](#H015)
5. [Tela de Acesso: Estadual](#H016)
6. [Painel de Dados](#H002)
7. [Painel de Dados: Ideb](#H003)
8. [Painel de Dados: Matrículas](#H004)
9. [Painel de Dados: Docentes](#H005)
10. [Painel de Dados: Complexidade da Gestão](#H006)
11. [Painel de Dados: Esforço Docente](#H007)
12. [Painel de Dados: Adequação da Formação Docente](#H008)
13. [Comparação Ideb](#H009)
14. [Comparação Ideb: Nacional](#H010)
15. [Comparação Ideb: Regional](#H011)
16. [Comparação Ideb: Estadual](#H017)
17. [Comparação Ideb: Escolar](#H012)



***

## Histórias de Usuário

Histórias de usuário são formas de descrever requisitos do sistema através da participação ativa do cliente, utilizando frases que descrevem uma funcionalidade que um determinado _ator_ deseja que o sistema possua. Toda história é identificada com o prefixo **H** seguido por um identificador numérico.

As histórias nessa página seguem o seguinte template: "Como um **_\<ator do sistema/papel do usuário\>_**, eu gostaria de **_\<fazer algo no sistema\>_**, para **_\<gerar algum valor\>_**."

***

### Acesso ao Sistema

As histórias dessa subseção são relacionadas com o acesso ao sistema pelos usuários.

#### <a name="H001"></a> [H001] Acesso ao Sistema
**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de acessar o sistema usando a identificação da minha escola (_Código INEP_ e/ou outros), para acessar os dados relativos à minha instituição de ensino.

**Explicação**: _o objetivo desse requisito é permitir que um gestor tenha acesso aos dados específicos da sua escola._

#### <a name="H013"></a> [Épico][H013] Tela de Acesso
Esse épico contém todas as histórias relativas à tela de acesso do sistema.

**Descrição em forma de história de usuário**: Como **gestor**, eu gostaria de ver dados gerais sobre a educação brasileira ao acessar o sistema, para me manter atualizado sobre a educação brasileira.

**Explicação**: _o objetivo desse requisito é permitir que um gestor possa compreender sobre a educação brasileira de forma mais geral e se manter atualizado sobre os principais indicadores._

**Dados gerais**: As histórias desse épico utilizam o termo dados gerais para se referir ao conjunto dos seguintes indicadores educacionais: (i) esforço docente médio; (ii) regularidade docente média; (iii) distorção idade série média; (iv) complexidade de gestão escolar média; (v) adequação de formação docente média.

**Histórias**: _H014, H015, H016._

#### <a name="H014"></a> [H014] Tela de Acesso: Nacional
**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ver dados gerais sobre a educação brasileira a nível nacional ao acessar o sistema.

**Explicação**: _o objetivo desse requisito é permitir que um gestor possa compreender sobre a educação brasileira no âmbito nacional._

#### <a name="H015"></a> [H015] Tela de Acesso: Regional
**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ver dados gerais sobre a educação brasileira a nível regional ao acessar o sistema.

**Explicação**: _o objetivo desse requisito é permitir que um gestor possa compreender sobre a educação brasileira no nível das 5 regiões._

#### <a name="H016"></a> [H016] Tela de Acesso: Estadual
**Prioridade**: _Desejável_

> Como **gestor**, eu gostaria de ver dados gerais sobre a educação brasileira a nível estadual ao acessar o sistema.

**Explicação**: _o objetivo desse requisito é permitir que um gestor possa compreender sobre a educação brasileira no âmbito estadual._

***

### Painel Inicial

As histórias dessa subseção são relacionadas com o Painel Inicial após o acesso ao sistema.

#### <a name="H002"></a> [Épico][H002] Painel de Dados
Esse épico contém todas as histórias relativas ao painel de dados da escola do usuário.

**Descrição em forma de história de usuário**: Como **gestor**, eu gostaria de acessar um painel com os dados mais recentes sobre minha escola, para escolher quais desses dados merecem uma maior atenção.

**Explicação**: _o objetivo desse requisito é permitir que o gestor tenha uma visão geral do funcionamento de sua escola logo após acessar o sistema. Os atributos que identificam uma escola são: Nome, Código INEP, Endereço, Telefone._

**Histórias**: _H003, H004, H005, H006, H007, H008._

#### <a name="H003"></a> [H003] Painel de Dados: Ideb

**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ver o Ideb da minha escola no último ano (Anos Iniciais e Anos Finais), para compreender a aprendizagem dos alunos.

**Explicação**: _esse requisitos define um dos dados que deve ser exibido no painel de dados._

#### <a name="H004"></a> [H004] Painel de Dados: Matrículas

**Prioridade**: _Importante_

> Como **gestor**, eu gostaria de ver a quantidade de matrículas na minha escola no último ano.

**Explicação**: _esse requisito define um dos dados que deve ser exibido no painel de dados._

#### <a name="H005"></a> [H005] Painel de Dados: Docentes

**Prioridade**: _Importante_

> Como **gestor**, eu gostaria de ver a quantidade de docentes da minha escola no último.

**Explicação**: _esse requisitos define um dos dados que deve ser exibido no painel de dados._

#### <a name="H006"></a> [H006] Painel de Dados: Complexidade da Gestão

**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ver a complexidade da gestão da minha escola.

**Explicação**: _esse requisitos define um dos dados que deve ser exibido no painel de dados._

#### <a name="H007"></a> [H007] Painel de Dados: Esforço Docente

**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ver o esforço docente da minha escola.

**Explicação**: _esse requisitos define um dos dados que deve ser exibido no painel de dados._

#### <a name="H008"></a> [H008] Painel de Dados: Adequação da Formação Docente

**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ter acesso aos índices de adequação da formação docente na minha escola.

**Explicação**: _esse requisitos define um dos dados que deve ser exibido no painel de dados._

***

### Comparação do Ideb

As histórias dessa subseção são relacionadas com as funcionalidades de comparação do Ideb.

#### <a name="H009"></a> [Épico][H009] Comparação Ideb

Esse épico contém todas as histórias relativas às comparações de Idebs.

**Descrição em forma de história de usuário**: Como **gestor**, eu gostaria de ter acesso a um comparativo do Ideb da minha escola com relação à média nacional, regional e outras escolas, para compreender como minha escola está em relação a outras.

**Explicação**: _o objetivo desse requisito é permitir que o gestor compreenda sua escola em termos do Ideb, comparando com diferentes referências (outras escolas, média regional, média nacional)._

**Histórias**: _H010, H011, H012, H017._

#### <a name="H010"></a> [H010] Comparação Ideb: Nacional

**Prioridade**: _Essencial_

> Como **gestor**, eu gostaria de ter acesso a minha nota do Ideb e a média nacional do Ideb no último ano.

**Explicação**: _esse requisito faz parte da comparação com o Ideb._

#### <a name="H011"></a> [H011] Comparação Ideb: Regional

**Prioridade**: _Importante_

> Como **gestor**, eu gostaria de ter acesso a um mapa que mostre a média regional do Ideb, para comparar com o Ideb da minha escola.

**Explicação**: _esse requisito faz parte da comparação com o Ideb._

#### <a name="H017"></a> [H017] Comparação Ideb: Estadual


Prioridade: Desejável

> Como **gestor**, eu gostaria de ter acesso a um mapa que mostre a média estadual do Ideb, para comparar com o Ideb da minha escola.

**Explicação**: _esse requisito faz parte da comparação com o Ideb._

#### <a name="H012"></a> [H012] Comparação Ideb: Escolar


Prioridade: Essencial

> Como **gestor**, eu gostaria de ter acesso a um ranking que me permita comparar a minha nota do Ideb com a nota do Ideb de outras escolas.

**Explicação**: _esse requisito faz parte da comparação com o Ideb._

***

_Essa página foi revisada pela última vez em 01/05/2022._
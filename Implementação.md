[< Voltar](https://github.com/tiagoomendess/SoftwareEngeneering/wiki/Home)
# Implementação

O software vai ter três camadas distintas, Apresentação, Regras de Negocio e Armazenamento de dados. Na camada dos dados temos os Modelos. Esses modelos vão fazer a gestão dos objectos, decidindo quais os que ficam em memória e os que permanecem na base de dados e não em memoria. Para melhorar a performance, os objectos que possuam mais do que um outro objecto não vão ter uma lista de objectos desse tipo. Por exemplo, Contrato não terá uma variável que contem todas as leituras. No entanto já vai ter uma variável de Morada, uma vez que é apenas uma. Através do objecto vai ser possível aceder aos outros através de métodos, mas apenas à medida que é preciso e não transportamos sempre toda a informação.

# Código

O código  referente à implementação deste trabalho encontra-se disponível na seguinte ligação https://github.com/tiagoomendess/SoftwareEngeneering.

# Deployment Diagram

![](https://i.imgur.com/0S4cYVQ.png)
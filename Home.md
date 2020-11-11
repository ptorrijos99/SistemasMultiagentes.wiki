## Objetivos de los Agentes (principalmente el agente Cliente):

- **Agente Cliente:**
   - Oc1: El objetivo principal del Cliente es comprar los productos que le asigna el Monitor.
   - Oc2: Para tener éxito, debe de conocer la mayor cantidad de Tiendas posible para asegurarse de tener más posibilidades de que haya stock de los productos que necesita, por lo que este podría ser otro objetivo.
   - Oc3: Además, debe de intentar ser lo más rápido posible para adelantarse a otros Clientes y no quedarse sin stock.

- **Agente Tienda:**
   - Ot1: Su objetivo principal es vender el stock de productos a los Clientes.
   - Ot2: También tiene que compartir con los Clientes las Tiendas que conocen el resto de Clientes que estén comprando en ese momento.

- **Agente Monitor:**
   - Om1: Su objetivo principal es monitorizar todo el tráfico de compras que se realice en cada momento.
   - Om2: Además, tiene que dar a cada Cliente un ID único, la lista de productos a comprar y 2 Tiendas conocidas.
   - Om3: Así mismo, tiene que dar a cada Tienda un ID único y la lista de productos con su stock.


***

## Modelo de Dependencias para el Cliente

- **El Cliente depende del Monitor:**
   - Dcm1: El Cliente necesita que el Monitor le proporcione un ID único.
   - Dcm2: El Cliente necesita que el Monitor le proporcione una lista de tiendas conocidas.
   - Dcm3: El Cliente necesita que el Monitor le proporcione una lista de productos a comprar.

- **El Cliente depende de las Tiendas:**
   - Dct1: El Cliente necesita que las Tiendas conocidas cuenten con los productos que necesita comprar y tengan suficiente stock.
   - Dct2: Si no es así, el Cliente necesita que las Tiendas que él conoce le faciliten las Tiendas que conocen los demás Clientes que están comprando en ese momento para poder buscar los productos en dichas Tiendas.

- **Las Tiendas dependen de los Clientes:**
   - Ctc1: La tienda necesita que los clientes compren para ir vaciando el _stock_.

- **El Cliente depende de los otros Clientes:**
   - Dcc1: El Cliente depende de los demás Clientes ya que si éstos se le adelantan y compran los artículos que necesitan de las Tiendas, le pueden dejar sin stock.
   - Dcc2: Además, el Cliente depende de que los otros Clientes informen a las Tiendas sobre las Tiendas que conocen para que éstas le puedan informar a él, y así poder comprar sus productos.

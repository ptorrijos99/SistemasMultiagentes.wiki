### Modelo de Dependencias para el Cliente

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
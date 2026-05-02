## Features

* Draw a graph of recipes connected by the products consumed and produced
* Automatic or manual layout of graph nodes
* Highlight of connected recipes
* Input of requested item or fluid
* Automatic computation of a machine layout

## How to start
To build a graph, it is necessary to select the recipes that are included in the graph.

### Start 1
* Enter graph mode (**Alt K** or top button)
* Select recipe visibility **All**
* Click on recipes to include 
* Select recipe visibility **Selection**
* Click on product end point in recipe to display a list of recipe able to connect 

### Start 2
* Select recipe visibility **Selection**
* Click on button **Add**
* Select a **Search item** for example
* Select **Path to build** in action list
* Click the Select all button

### Start 3
* In the nauvis surface, **Control click** on the graph button (top left). A selection tool is put on the cursor.
* Select the part of the base to analyze

### Start 4
* Enter graph mode (**Alt K** or top button)
* Select recipe visibility **Selection**
* Click on button **Add**
* Select a **Item** to build
* Click on the combo box of one recipe, it adds the recipe to the selection
* On the recipe object in the graph, click on the products of the recipe to add more connected recipes (red rectangle below).
![doc1](https://github.com/Telkine2018/factory_graph/assets/61066020/9497c89a-8256-4c10-a997-8aac823cd3a0)


## Graph edition

- On graph, **Left click** select or deselect a recipe (toggle)
- On graph, **Right click** remove a recipe from a graph and get it at cursor. It can be put at another position on the graph. The key **Delete** has the same effect.
- On graph, **Control Left click** edit the properties of a recipe especially for production
- On graph, use the arrow **Up**, **Down**, **Left**, **Right** to move a recipe under the mouse cursor
- The tools **Deconstruction planner** unselects the recipes
- Blueprinting works as excepted especially to cut and paste part of the graph or save in blueprint book
- In panels, **Right click** on a recipe open the recipe list panel

## Production

Once the recipes are selected, the production panel (button **Production**) allows to define the expected output of product.
Click on a product to define the quantity of this product. A negative value means that the product in consumed by the recipes and not produced
(can be used to compute the end product quantity from the ingredients).

![alt](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/production_panel.png)

![alt](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/production_panel_target.png)

The matrix solver tries to compute the production/consumption of all products assuming that all intermediates products are consumed by the selected recipes.

If all works fine, a setup of machine is proposed.

If the matrix solver failed, it probably means that the constraint on intermediates products should be relaxed. **Ctrl Click** on some products to release the constraints (generally the products that are injected outside or are in excess, such as water or byproducts). The mods tries to propose some item/fluid but the choice are often not relevant. It is not easy to find the right products to unconstraint. In **Space exploration**, good choice is 
**"Thermofluid 25"** and **"Blank data card"** for first level research.

### Manual mode

In the manual mode, you can select the count of machine for each machine individually with a (+)/(-) button. The mod compute the consumed and produced quantity for each items/fluid. You can add 10/1/0.1 machines to have accurate computation.

The manual mode is active if there is no target production defined, or if the automatic mode fails to solve the define objectives. it can also be activated with the button <M> on the top of the production panel. In this case, the count of machine is copied from the automatic mode and can be modified.

## Layers

A layer can be assigned to a recipe (**Shift click** on recipe on graph). A layer can be any signal. The current layer is choosen in the general settings. 

If the visibility **"setting"** is selected, only layers selected in the general settings are displayed and present in the production panel. But the layers has no effect on the production computation (only display)

## Recipe panel

The recipe panel display the list of recipe that consume or product a specific item or fluid. It shows also the currently selected recipe.

![alt](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/recipe_panel.png)


A click on the button ![arrow](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/goto.png) allows to position the recipe on the graph. **Shift Click** find the machines in the origin surface which run the recipe, and highlight them.

![alt](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/machine_highlight.png)

## Temperature

- In some recipes, it is possible to choose the temperature for some input fluids or some output fluids. 
- Fluid with different temperatures are considered as  different products and cannot be connected together. 
- The values of the temperatures are the temperature of the output fluids of the the known recipe. At this time, it is not possible to define new temperatures, but this functionality will be added if necessary.

![alt](https://raw.githubusercontent.com/Telkine2018/resources/main/factory_graph/temperature.png)

## Commands

- <CONTROL><LEFT-CLICK> on a recipe or a product in the graph will lock the display of dash lines. Another <CONTROL><LEFT-CLICK> will unlock the display of dash lines.
- In the origin surface, <SHIFT><CONTROL><RIGHT-CLICK> on a machine show other machines sharing product or ingredients (view description)
- In the graph view <SHIFT><CONTROL><RIGHT-CLICK> on a recipe, highlight the recipe in the production panel.
- In the origin surface, <MIDDLE-CLICK> on a machine switch to graph view and show the recipe of the machine.
- In the graph view, <MIDDLE-CLICK> on a recipe exit the graph view and highlights the machines which run the recipe.
- The production panel displays the layer of a recipe, with a green background if the recipe has some machine
- In the origin surface, <SHIFT><CONTROL><RIGHT-CLICK> with an item/ghost in hand (or an selected entities), opens the recipe panel on this item.

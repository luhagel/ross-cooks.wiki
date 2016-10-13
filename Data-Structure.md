# Data Layout, both in the local .json and later Firebase DB

The Recipes get stored in an _Array_ called Recipes.
The Array contains a js object for each individual recipe:
* **Title:** The publicly shown name of the recipe -> "Turkey Salad"
* **Rating:** The current user rating on a scale from 0 to 5
* **Difficulty:** The assumed difficulty, 1 -> Easy, 2 -> Medium, 3 -> Hard
* **Image:** name of the images asset -> "turkey_salad.jpg"
* **Tools:** an _array_ of _strings_ containing all the necessary tools
* **Ingredients:** an _array_ of _strings_ containing all the needed ingredients
* **Tags:** an _array_ of _strings_ containing all the tags
* **Steps:** an _array_ of _objects_, each containing the info for one step
  * **Step_Title:** The steps Title -> "Cut Chicken"
  * **Image:** The steps Image/Animation name
  * **Description:** The full description/instructions of the given step


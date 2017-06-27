### Intro

After a sufficient AI model has been developed, that model will be saved to file for continued usage.  That file will be named `ai/ai.pickle`, as it will be created using [the `pickle` module](https://docs.python.org/3/library/pickle.html).  Currently, there exist two models in development, `ai/ai_{time,beyer}.pickle`.  These files are used in `lib/load_ai.py` to load an AI model and predict the outcome of a specific race.  

> *NOTE:* The imports in many of these files are somewhat relative, and assume the entire program is being run from `ai-trust-testbed/main.py`.  If a file is run from elsewhere, the imports may be incorrect.  

### `lib/load_ai.py`

The main function to be used elsewhere in this script is `get_positions`, which takes three strings as parameters.  The function takes a place, date, and race number, and returns a list of horses, sorted in their predicted finishing order.  Each horse in the list is a dictionary, with information stripped down to only what is used by the program.  

The function first loads the initial list of horses given the identifying info using `load_horsedata`.  The data is converted into a separate structure where the dictionaries are lists instead, to be used with the AI models loaded from `get_ai`, which unpickles models from file.  The horses' predicted times and Beyer Figures are generated and attached to the original dictionaries.  The list is then sorted by one of these metrics, formatted and returned.  
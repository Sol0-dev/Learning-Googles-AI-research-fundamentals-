## Probabilities

[<img width="228" height="42" alt="image" src="https://github.com/user-attachments/assets/ee200b3d-23e5-481a-8403-70a05f7f5751" />](https://colab.research.google.com/github/google-deepmind/ai-foundations/blob/master/course_1/gdm_lab_1_1_create_your_own_probability_distribution.ipynb)
### Notebook

### Task edit each word probability base on your preferred answer to know how changing probability affects how the language model responds 

```
candidate_words = [
    "food",
    "snacks",
    "leftovers",
    "her",
    "for",
    "water",
    "photosynthesis",
    "pyramid",
]
```

```
# Enter the probabilities for the candidate words to follow the
# prompt "Jide was hungry so she went looking for".
your_mental_model = [0.4, 0.3, 0.2, 0, 0, 0.1, 0, 0]
```

```
# This function runs several checks to verify that your_mental_model defines
# a proper probability distribution.
probabilities.test_probabilities(candidate_words, your_mental_model)
```

```
chosen_word = random.choices(candidate_words, weights=your_mental_model)

print(f"Jide was hungry so she went looking for {chosen_word[0]} ...")
```

```
set probablities

candidate_words = [
    "food",
    "snacks",
    "leftovers",
    "her",
    "for",
    "water",
    "photosynthesis",
    "pyramid",
]
```

```
# Enter the probabilities for the candidate words to follow the
# prompt "Jide was hungry so she went looking for".
your_mental_model = [0.4, 0.3, 0.2, 0, 0, 0.1, 0, 0]
```

```
# This function runs several checks to verify that your_mental_model defines
# a proper probability distribution.
probabilities.test_probabilities(candidate_words, your_mental_model)
```

```
SLM
chosen_word = random.choices(candidate_words, weights=your_mental_model)

print(f"Jide was hungry so she went looking for {chosen_word[0]} ...")
```
## Thoughts
Here I learn that language models does really a random word generator built as non deterministic and I see possibilities now that I learn that it can generate new ideas new information with the much data base on the tuning of probabilities

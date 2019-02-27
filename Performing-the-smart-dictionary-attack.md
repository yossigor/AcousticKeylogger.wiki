This attack is used to generate a dictionary for the victim's password. You will need a trained model and a folder containing recordings of the victim's password.
run:
`python3.7 get_smart_dictionary.py --passwords_recordings_folder <passwords folder> --dictionary_output <dictinary output file> --model_file <model file>`

It will prompt to you histograms with the probabilities of a key to be the actual key in the password.
For example, We run this script for a password: "PASSWORD" and the first plot is:

![](https://i.imgur.com/6TReRSH.png)

After the graphs are prompted for all the keystrokes the dictionary will be in the given dictionary_output location.

The smart dictionary is sorted by the “probability” of the guess.

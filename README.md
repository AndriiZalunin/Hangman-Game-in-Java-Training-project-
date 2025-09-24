# Hangman Game in Java (Training project)

## Overview

In this game, the user must guess the letters of a randomly selected word. 
With each incorrect attempt, a person icon will gradually appear until the player loses.

## In details

The project directory contains a text file with the words used, which can be supplemented. 
All words from `word.txt` are written to an array.
```Java
public static void main(String[] args) {
    String filePath = "src\\words.txt";
    ArrayList<String> words = new ArrayList<>();

    try (BufferedReader reader = new BufferedReader(new FileReader(filePath))){
        String line;
        while ((line = reader.readLine()) != null){
            words.add(line.trim());
        }
    }
    catch (FileNotFoundException e){
        System.out.println("Could not find file");
    }
    catch (IOException e){
        System.out.println("Something went wrong");
    }
    //...
}
```
Next, using the `Random` object, an index of the element (word) that needs to be guessed will be selected within the length of the `words` array.

The console displays a string of underscores equal to the length of the selected word.
Each correct answer fills in the blanks with the specified letter.
An incorrect answer adds elements to the human icon.
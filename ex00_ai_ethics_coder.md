# Part A: The Critical Distinction

1. Write down your honest answers:

       * Q: How have you used AI for coding so far?
         - ANS:
        
            I use AI to debug my code when I tried debugging it mysself several times and stuck there, or when I contacted my colleague and we can't find the solution. I also use it to dive in particular thing and explore many alternative ways for writing the code.

       * Q: Do you ask AI for solutions before trying yourself?
          - ANS:

            Nope, I always try solving the problems myself, debug my code, fix errors, understanding the flows. I only use AI when I stuck and cound't find the solution for long time, or even contact my colleague and still can't fix the problem, then I will use the AI ethically and I don't directly copy what it gives me and paste it, I use to reflect on it and think deeper, and use my own word or syntax.

       * Q: Can you explain code you've submitted without AI's help?
         - ANS: 
           
           Sure, I can explain it because I do it myself, I know the logic behind it.
            

       *  Q: What would if AI was suddenly unavailable during exam or interview ?

          - ANS: 

           I can answer the questions based on my ability because I do not rely on AI, so, I will try to answer what I know.


2. Identify your current pattern: Which learner are you now?

      * Learner B: "AI is my learning amplifier"

 - Asks: "Why does this approach work? What are the trade-offs?"
 - Tests understanding by explaining concepts
 - Uses AI to explore deeper, not to avoid thinking


3. Write a brief paragraph: Where are you now, and where do you want to be?
   
      - ANS:
       As a Potential Software engineer, I can say I have begin my journey in a right path, where I do not rely solely on AI, rather, I only use it as a learning amplifier to assist me to be a better learner. 
       I want to be a learner and a researcher who will build the right habits for consistent lifelong learning, using AI as a ladder to think deeper. My utmost goal is to become irreplaceable by developing judgment, systems thinking, and a strong understanding of what I build.


# Part B: The Wrong Way vs. The Right Way


     Track B — The Right Way
  
    1. Write pseudocode for a palindrome check

     * ANS:
     
        START

        FUNCTION is_palindrome(string)

        SET length = length of the string FOR i from 0 to (length // 2)

        IF string[i] is NOT equal to string[length -i -1] 

        THEN RETURN False 

        END IF 

        END FOR

        RETURN True

        END FUNCTION

        END


    2. Implement your solution in Python


def is_palindrome(string): # function declaration

    length = len(string)   # assigning length of the string

    for i in range(0, length // 2):  # looping through and dividing the string by 2
        if string[i] != string[length - i - 1]: # if condition
            return False   #return false if the condition was not satisfied

    return True  # else, return true if the condition was met

  
   * Code testing:


def main():

    string1 = "racecar"
    print(is_palindrome(string1))

    string2 = "hello"
    print(is_palindrome(string2))

    string3 = "A man a plan a canal Panama"
    print(is_palindrome(string3))


main()


## Step 2: Strategic AI use After you have a working solution, ask AI:

   1. What's the time complexity?
     -Ans: the time complexity is O(n)

   2. What edge cases am I missing?
     -Ans: the code does not handle empty strings, space in characters, case sensitive, single character, and punctuation.

   3. Alternatives and trade-offs?
     -Ans: there are alternatives like reverse string, clean string, etc.
      There approach trade-offs are memory efficient (O(1)), stops early on mismatch, good performance, but doesn’t handle formatted text unless modified.

   4. How does it perform on very long strings?
      -Ans: It performs well even on large inputs, because it uses a constant memory O(1), so it scales well.


## Step 3: Reflection

   * Q: What did you learn by struggling first?
     -Ans: I learnt that struggling at first makes you to think critically, challenge yourself, and make research that will help you get more insight on the problem, and explore alternative solutions.

   * Q: How is your understanding different than if you'd just asked for the solution?
     -Ans: You can use AI to learn, explore, and deepen your undertstanding, but trying it or writing it yourself without using AI helps you develop a problem solving skills and deep thinking strategy.

   * Q: Can you now implement similar functions (reverse a string, find duplicates) without AI?
     -Ans: Yes, I can.

   * Q: What mental model did you build?
     -Ans: Deep and conceptual thinking.

# Part C: Testing Your Understanding

     Modify your palindrome code to:

          * Ignore spaces and punctuation
          * Make it case-insensitive
          * Return the position where the string stops being a palindrome (if not a palindrome)

def is_palindrome(string):

    cleaned = ""

    # Step 1: remove spaces and punctuation (case-insensitive)
    for char in string:
        if char.isalnum():
            cleaned += char.lower()

    # Step 2: compare from both ends
    left = 0
    right = len(cleaned) - 1

    while left < right:
        if cleaned[left] != cleaned[right]:
            return False, left, right

        left += 1
        right -= 1

    return True, None, None


   * Code testing:

def main():

    string1 = "racecar"
    print(is_palindrome(string1))

    string2 = "hello"
    print(is_palindrome(string2))

    string3 = "A man a plan a canal Panama"
    print(is_palindrome(string3))


main()


# Part D: The Fairness Contract

  1. I will use AI when:

    After I've attempted a problem for at least 20 minutes

    To understand why my solution works/doesn't

    To explore alternatives after I have a working solution

    To deepen my thinking on a problem and solution

  2. I will NOT use AI when:

    I haven't tried the problem myself

    I'm taking an assessment or test

    I need to build fundamentals

    I am writing exams, tests, or during interviews.

  3. I know I'm using AI fairly when:

    I can explain my code without looking at AI's response

    I could solve similar problems without AI

    I feel more confident in my abilities

    I can still learn with peers, discuss discuss with them on a particular problem without relying solely on AI.

     

  **Halifa Rabiu Ibrahim**

  Fellow, Learn2Earn NG

  February 10, 2026


# Part E: Real-World Scenario Analysis

 * Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?
   -Ans: Honestly speaking, I will first try my best and answer what I can, but I know that I might fail because I relied on AI solely. I will tell him that I have always just used AI to design systems, and it just works, I have never had to think about it before. But from now on, I will develop the habit of deep thinking and research on every code whether I write it myself or generate it using AI.

 * Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?
   -Ans: I don't think I can fix it because the code generated by AI is so complex, lacks system thinking strategy, and since I am not the one who wrote the code, I just generated it, I am not sure that I can fix it, no matter the time I spent on it.

 * New tech with little documentation: If you never learned to read docs and experiment, what happens?
   -Ans: It will be so difficult for me to work with it due to lack of technical-know-how. So, I will use some AI tools to amplify my knowledge.

 * Write a paragraph: How does using AI fairly now prepare you for these scenarios?
  -Ans: Using AI fairly and using it as a learning amplifier not a code generator prepares me to be irreplaceable by AI and to think deeply about the logic behind the code, system architecture, and the concept of the programming language.


# Part F: Building Irreplaceable Skills

    * SKILLS: Problem decomposition 
       -RATINGS: 3/5

    * SKILLS: Systems thinking 
       -RATINGS: 2/5

    * SKILLS: Critical evaluation
       -RATINGS: 3/5

    * SKILLS: Debugging mindset 
       -RATINGS: 4/5

    * SKILLS: Conceptual understanding (the "why")
       -RATINGS: 3/5
       
  
Lowest skill rating: Systems thinking

   -Action plan: 
    1. I will try study and understand the basic system designs and architecture
    2. I will concentrate on learning data flow diagrams so that I can develop the thinking ability of how components interact with one another
    3. I Take time studying the system so that I can develop the system thinking and also compare multiple alternatives and solutions.


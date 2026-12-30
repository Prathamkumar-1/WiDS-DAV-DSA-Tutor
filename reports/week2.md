# Week 2 Report: Pratham kumar (Prathamkumar-1)

Copy this file to `reports/week2.md` and fill it in as you finish each task.
Write it yourself, in your own words. Do not paste AI-written text.
It is about your experience, not about being right. Failed attempts are welcome, and so is "I asked AI to explain X".
A few honest lines per question is enough.

## Setup
- Laptop OS (and WSL or Colab?): Windows, ran the exercises in Ubuntu
- Ollama model I used: Qwen3.5:4b

## Task 1: Running code safely
1. What I tried first: I ran the sandbox checks on Windows. The Python and syntax checks worked, but the C++ checks failed so I ran the practice programs in WSL instead.
2. What went wrong or confused me: Repair A ran with verdict `OK` but printed `0`, not the expected `-3`.
3. What I did about it (docs, a friend, AI): I checked the task instructions and used AI to understand the error message. I also ran the program in WSL and saw the same result, which confirmed that the issue was not with the sandbox.
4. One thing I understand now: The sandbox checks are useful for catching syntax errors and runtime errors, but they may not catch logical errors in the code. 

## Task 2: The bug set
1. What I tried first: I began by choosing four small but realistic programs and making one clear change in each.
2. What went wrong or confused me: Finding an input that actually reached the bug was harder than I expected. 
3. What I did about it (docs, a friend, AI): I read the bug-set notes and used AI to clarify a few things when I was unsure. I then tested my candidate inputs against the programs and used `scripts/add_entry.py` to save only the entries that passed validation.
4. One thing I understand now: A good bug set needs both mistakes and correct code.

## Task 3: The stress tester
1. What I tried first: I began by reading how the stress tester compares a student's code with a brute-force solution on many small random inputs.
2. What went wrong or confused me: It was not always obvious why a test failed or where the random inputs should start. I also had to be careful not to mistake a slow program for a broken one, because a correct solution can simply take more time.
3. What I did about it (docs, a friend, AI): I used the task notes and checked the stress-testing examples when I got stuck. I also compared the inputs found by the tool with the cases I had found by hand in Task 2 and used the shrinking process to make them easier to understand.
4. One thing I understand now: Random testing is useful for finding hidden mistakes, but "no difference found" is not proof that the code is correct. A small counterexample is much more useful than a large one because it shows the exact kind of input that breaks the solution.

## Task 4: The speed checker
1. What I tried first: I ran `scripts/speed.py --bug mentors-11 --claim "O(n)"`, repeated that same check once, and ran `mentors-13` for exponential recursion.
2. What went wrong or confused me: The measured slope for `mentors-11` was noisy and did not look cleanly like O(n^2), even though the code clearly has two loops.
3. What I did about it (docs, a friend, AI): I compared the results across both runs and used the stop-point jump in `mentors-13` as the more reliable evidence. I also checked the task's description of timing whole programs and its rule that a stopped size is too slow.
4. One thing I understand now: A time limit cannot always be predicted from a smooth slope; if a larger size does not finish, the speed checker can decide `TOO SLOW` directly. I also learned that noisy laptop timings can change the numeric slope, while the verdict and stop size are often stable.

## Task 5: The tutor's brain
1. What I tried first: I read the task instructions and the code in `tutor/agent.py`, then I implemented the main agent loop in the `run_agent` function, which handles the conversation with the model and the execution of tools.
2. What went wrong or confused me: I initially struggled with implementing the main agent loop, particularly in handling the conversation with the model and the execution of tools.
3. What I did about it (docs, a friend, AI): I implemented the main agent loop in the `run_agent` function, which handles the conversation with the model and the execution of tools.
4. One thing I understand now: The tutor's brain needs to be able to reason about the code and the problem, not just execute tools.

## Task 6: Measuring the tutor
1. What I tried first:
2. What went wrong or confused me:
3. What I did about it (docs, a friend, AI):
4. One thing I understand now:

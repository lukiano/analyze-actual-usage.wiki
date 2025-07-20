I tried using LLM to convert the function to TypeScript to see what it would do.

First, I tried with Claude 4, but it leaked the abstraction.
<img width="1913" height="1068" alt="Screenshot 2025-07-20 at 12 07 18" src="https://github.com/user-attachments/assets/5b799e64-b35b-44a3-bcab-96e6d110f55a" />

Then I tried with Gemini 2.5 pro, with the same result.
<img width="1913" height="1068" alt="Screenshot 2025-07-20 at 12 08 03" src="https://github.com/user-attachments/assets/edda3110-fde1-4b3b-a371-f1071f698a69" />

When I said to avoid leaking abstractions, it would remove the explicit return type unnecessarily.
<img width="1913" height="1068" alt="Screenshot 2025-07-20 at 12 08 59" src="https://github.com/user-attachments/assets/dbf11a5c-08d0-4275-bcd9-3f8257a1197d" />

I asked more explicitly, and it just recreated the type.
<img width="1913" height="1068" alt="Screenshot 2025-07-20 at 12 12 12" src="https://github.com/user-attachments/assets/768fba50-de74-40d2-bdc1-72244cb7bba4" />

Only when I requested that the function shouldn't return any value did it produce the correct output.
<img width="1913" height="1068" alt="Screenshot 2025-07-20 at 12 12 58" src="https://github.com/user-attachments/assets/52648d22-ca5d-44ad-b215-c6cdec3088d7" />

The LLM wasn't able to infer it from how the function is used.
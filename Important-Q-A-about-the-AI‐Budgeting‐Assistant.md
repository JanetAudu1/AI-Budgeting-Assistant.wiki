### FAQ for Budgeting Assistant Application

1. **Q: What frontend framework is used in this application?**  
   **A:** The frontend is built using **Streamlit**, a Python library for creating web applications with minimal code.

2. **Q: How does the backend handle API requests?**  
   **A:** The backend uses **FastAPI**, a modern, fast web framework for building APIs with Python 3.9+.

3. **Q: What database system is used for storing user data?**  
   **A:** Currently, the application does not use a database system. User data is handled in-memory during the session.

4. **Q: How is the OpenAI GPT-4 model integrated into the application?**  
   **A:** The application uses the **OpenAI API** to send prompts and receive responses from GPT-4, which generates personalized financial advice.

5. **Q: What method is used for parsing and processing bank statements?**  
   **A:** Bank statements are uploaded as **CSV files** and processed using **Pandas**, a data manipulation library in Python. The exact function is input_handlers.calculate_expenses()

6. **Q: How does the application handle data validation?**  
   **A:** Data validation is managed using **Pydantic models** for type checking. Business logic validation is handled within a custom data_validation class.

7. **Q: What visualization library is used for creating charts?**  
   **A:** The application uses **Matplotlib** in charts.py for generating visual charts and graphs of financial data.

8. **Q: How is user authentication implemented?**  
   **A:** The current implementation does not include user authentication. It is a single-session application without persistent user accounts.

9. **Q: What method is used for streaming AI-generated advice to the frontend?**  
   **A:** The backend uses a generator function, `recommender.generate_advice_stream()`, to stream advice chunks, which are displayed incrementally on the frontend.

10. **Q: How does the application handle errors, especially during API calls?**  
    **A:** The application uses **try-except blocks** to catch and log errors, particularly during API calls and data processing.

11. **Q: What is the purpose of the `UserData` model in the application?**  
    **A:** The `UserData` model, defined using **Pydantic**, structures and validates user input data to ensure it meets the required format before processing.

12. **Q: How does the application calculate the user's savings rate?**  
    **A:** The savings rate is calculated using the `calculate_savings_rate` function, which computes the percentage of income saved based on total income and expenses.

13. **Q: What method is used for categorizing expenses?**  
    **A:** The application uses the `input_handlers.calculate_expenses` function, which groups withdrawals by category using the **Pandas** library.

14. **Q: How is the OpenAI API key managed securely?**  
    **A:** 
    - The API key is stored in an environment variable (`OPENAI_API_KEY`) via a `.env` file.  
    - The **dotenv** library loads the environment variables.  
    - The API key is accessed using `os.getenv` to retrieve the value.  
    - The retrieved key is set to the `openai.api_key` attribute.

15. **Q: What method is used for generating the income vs expenses chart?**  
    **A:** The `generate_income_vs_expenses_chart` function uses Streamlit’s built-in `st.bar_chart` to create a bar chart comparing total income and expenses.

16. **Q: How does FastAPI connect the frontend to the backend?**  
    **A:** The Streamlit frontend collects user financial data and sends it to the FastAPI backend, which validates the data and generates personalized advice using OpenAI’s GPT-4+ model. The advice is streamed back to the frontend in real-time and displayed to the user.

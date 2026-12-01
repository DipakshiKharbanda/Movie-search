# Movie-search
<<<<<<< HEAD
Code Explanation – Movie Search App
1. Functional Component (App): Main component responsible for rendering the Movie Search application interface.

2. useState Hook: Used to manage four states:
- search: Stores the movie name entered by the user.
- result: Stores movie details received from the API.
- error: Stores error messages.
- loading: Tracks whether an API request is in progress.
3. Event Handling: onChange captures user input, while onSubmit triggers the movie search operation.

4. searchMovie() Function: Main asynchronous function responsible for processing the search request and retrieving movie information.

5. preventDefault(): Prevents the browser from reloading the page when the search form is submitted.

6. trim(): Removes unnecessary spaces from the entered movie name.

7. Fetch API: Sends an HTTP request to an external movie database API to retrieve movie information.

8. Async/Await: Handles asynchronous API requests and waits for the server response.

9. JSON Parsing: Converts the API response into a JavaScript object for accessing movie details.

10. Error Handling (try-catch-finally): Handles API errors, failed requests and ensures the loading state is reset.

11. Conditional Rendering: Displays loading messages, error messages or movie details depending on the current application state.

12. JSX: Used to write the HTML-like structure of the React user interface.

13. State Updates: React automatically re-renders the component whenever its state changes, displaying the latest search results.

14. CSS Styling: Used to design the application's layout, colours, spacing and overall appearance.

15. Vite: Used as the frontend development and build tool for the React application.
=======
# sample
>>>>>>> 85d9899 (first commit)

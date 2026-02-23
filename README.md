# ReactFundamentals
# 🎬 Movie Watchlist Task

***Build a basic movie watchlist app where users can add and remove movies they want to watch.***

**Core Requirements:**

1. Create just 3 components:
   · App.js (main container)
   · AddMovie.js (form to add new movies)
   · MovieList.js (displays all movies)
2. Basic Features:
   Add Movies:
   ```jsx
   // Simple form with just a few fields
   function AddMovie({ onAdd }) {
     const [title, setTitle] = useState('');
     const [year, setYear] = useState('');
   
     const handleSubmit = (e) => {
       e.preventDefault();
       if (title && year) {
         onAdd({ title, year, id: Date.now() });
         setTitle('');
         setYear('');
       }
     };
   
     return (
       <form onSubmit={handleSubmit}>
         <input
           type="text"
           placeholder="Movie title"
           value={title}
           onChange={(e) => setTitle(e.target.value)}
         />
         <input
           type="number"
           placeholder="Year"
           value={year}
           onChange={(e) => setYear(e.target.value)}
         />
         <button type="submit">Add Movie</button>
       </form>
     );
   }
   ```
   ***Display Movies:***
   - Show list of added movies
   - Each movie shows title and year
   - Button to remove movie from list
**3. State Management:**
   - Use useState for the movies array
   - Pass data through props (parent to child)
   - Handle form inputs with useState

**Example App Component:**

```jsx
function App() {
  const [movies, setMovies] = useState([]);

  const addMovie = (newMovie) => {
    setMovies([...movies, newMovie]);
  };

  const removeMovie = (id) => {
    setMovies(movies.filter(movie => movie.id !== id));
  };

  return (
    <div className="app">
      <h1>My Movie Watchlist</h1>
      <AddMovie onAdd={addMovie} />
      <MovieList movies={movies} onRemove={removeMovie} />
    </div>
  );
}
```

**Simple Styling Requirements:**

- Center the app on the page
- Add some padding and margins
- Style the form inputs and buttons
- Make the movie list items look like cards

**Bonus Challenges (Pick 1):**

· Add a checkbox to mark movies as "watched"
· Add basic CSS hover effects
· Show a message when the list is empty
· Add a "Clear All" button

What They'll Learn:

- Creating and using components
- Props (passing data down)
- State management with useState
- Handling form inputs
- Event handling
- Basic array operations (add/remove items)

**Project Structure:**

```
src/
├── components/
│   ├── AddMovie.js
│   └── MovieList.js
├── App.js
└── index.js
```

**Starter Code:**

```jsx
// MovieList.js
function MovieList({ movies, onRemove }) {
  if (movies.length === 0) {
    return <p>No movies in your watchlist yet!</p>;
  }

  return (
    <div className="movie-list">
      {movies.map(movie => (
        <div key={movie.id} className="movie-card">
          <h3>{movie.title} ({movie.year})</h3>
          <button onClick={() => onRemove(movie.id)}>Remove</button>
        </div>
      ))}
    </div>
  );
}
```

**Success Criteria:**

- Can add movies with title and year
- Movies appear in the list when added
- Can remove movies from the list
- Form clears after submission
- Basic styling looks clean
- No console errors

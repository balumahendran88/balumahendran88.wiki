React Router First Program

import './App.css';
import {BrowserRouter, Routes, Route} from 'react-router-dom';


"function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<div>Home Page</div>} />

        <Route path="testing" 
        element={
          <div>Testing Page</div>
        } />
        
        <Route path="testingpage2" element={
        <div>Testing Page 2</div>
        } />

      </Routes>
    </BrowserRouter>
  );
}

export default App;

mobile-lab-server  -  finished Chapter 3 Assignment 1 "Tidy the Notes API" (BSE 6415 Mobile Application II, checked 2026-11-04)
================================================================================================================================
Use this ONLY if you have no working Assignment 1 folder. Practical Activity Guide #5 (data handling) starts from this folder.
Taking this zip does not give you the Assignment 1 marks.

server.js                      creates the app, switches on express.json(), plugs in the notes routes at /api/notes, listens on 3000
routes/notes.js                only the addresses (express.Router): GET /, GET /:id, POST /, PUT /:id, DELETE /:id
controllers/notesController.js one function per request (they take req, res and answer with a status + JSON)
models/notes.js                the notes array + nextId and the functions that change it (knows nothing about req or res)

1. Extract the zip to the Desktop: a folder called mobile-lab-server (no node_modules yet).
2. Drag the folder into VS Code, open a Command Prompt terminal (prompt ends with mobile-lab-server>).
3. npm install
4. node server.js
5. In Postman, the five requests of the assignment sheet:
   POST   localhost:3000/api/notes     Body -> raw -> JSON  { "title": "Amina" }   -> 201, note id 4
   PUT    localhost:3000/api/notes/4   { "done": true }                           -> 200
   GET    localhost:3000/api/notes/4                                              -> 200
   DELETE localhost:3000/api/notes/4                                              -> 200 { "message": "Note deleted" }
   GET    localhost:3000/api/notes                                                -> 200, the three original notes
Tested 2026-11-03 with Node 22, Express 5.

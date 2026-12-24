```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/new_note_spa.json
    activate server
    server-->>browser: new note 
    deactivate server

 
    Note right of browser: Creates a new note without rerouting and re-calling the whole thing
```
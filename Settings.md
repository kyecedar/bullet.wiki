- `bool=true` **SAVE_UNDO_BUFFER_TO_FILE**  
  Save the undo buffer within the document, so you have persistent undo history, even after closing the document.

- `int=50` **MEMORY_UNDO_BUFFER_SIZE**  
  Size of the undo buffer in memory. Any excess goes to the storage undo buffer.

- `int=100` **STORAGE_UNDO_BUFFER_SIZE**  
  Size of the undo buffer that is stored within the document file itself. Is recalled only after exhausting memory undo buffer.

- `bool=true` **COUNT_STROKES**  
  After each canvas action, increment a stroke counter that's saved with the document. The counter only goes up, undos don't affect it.
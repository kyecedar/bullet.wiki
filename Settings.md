## COUNT_STROKES
`bool` `true`  
After each canvas action, increment a stroke counter that's saved with the document. The counter only goes up, undos don't affect it.

## TAB_TO_RECENT
`bool` `false`  
When using the "Next Tab" and "Previous Tab" shortcuts, they will go in order of last accessed.

# UNDO

## SAVE_UNDO_BUFFER_TO_FILE
`bool` `true`  
Save the undo buffer within the document, so you have persistent undo history, even after closing the document.

## MEMORY_UNDO_BUFFER_SIZE
`int` `50`  
Size of the undo buffer in memory. Any excess goes to the storage undo buffer.

## STORAGE_UNDO_BUFFER_SIZE
`int` `100`  
Size of the undo buffer that is stored within the document file itself. Is recalled only after exhausting memory undo buffer.
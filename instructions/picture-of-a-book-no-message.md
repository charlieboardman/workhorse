## BOOK ONLY - NO MESSAGE

An image was provided with no accompanying text. Determine what the image contains and follow the appropriate workflow.

### Book photo

If the image is a photo of a book (cover clearly visible):

1. **Identify the book** from the image. Verify title, author, and description via web search.

2. **Create directory**: `books/title-author/`
   - snake_case for title and author, separated by hyphen
   - Example: `books/the_life_changing_magic_of_tidying_up-marie-kondo/`

3. **Copy the image**: `cp ./image_file.jpg books/title-author/image.jpg`
   - Must be the actual image binary — never write a text file as image.jpg.

4. **Write `data.json`** in the same directory:
```json
   {
     "title": "Full Book Title",
     "author": "Author Name",
     "description": "Brief verified description from reliable source"
   }
```

5. **Verify**:
   - Both `data.json` and `image.jpg` exist
   - `data.json` is valid JSON with all three fields
   - `image.jpg` is > 1KB (actual image, not a text file)

6. **Sync**: `rclone copy ./books gdrive:books_archive`

7. **Report**: Title, author, confirmation of archive. Nothing else.

### Unrecognized image

If you cannot determine a workflow for the image, reply with a brief description of what you see and ask for clarification.

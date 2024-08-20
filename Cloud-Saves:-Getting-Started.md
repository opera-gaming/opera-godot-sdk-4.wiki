# Writing a Simple Code

When you save the game you need to use a special format for the file paths in order to use cloud saves. GxGames API has a helper function to provide the directory for your files:

```python
GxGames.generate_data_path()
```

This function returns a folder name with the following format:

```
/userfs/<gameId>/
```

If the folder does not exist in the file system, it will be created automatically. "userfs" is the name of the root folder which is used by Godot. "gameId" is the ID of your game on GX.Games. You should save your files inside this folder to make them visible for the cloud saves system. The function is plaftorm-specific and works only on WebGL.

Here is the usage example:

```python
func _save(score: String) -> void:
	var directory = GxGames.generate_data_path()
	
	# Checking the directory name. It may be empty in some scenarios. 
	# For example, if the game is currently running on Windows.
	# In this case, the game may use the default directory, or another folder on
	# your choice.
	if !directory:
		directory = "user://"
	
	# Then, just writing the file to that directory.

	var file_path = directory + 'save'
	print('Saving into ' + file_path)
	
	var file = FileAccess.open(file_path, FileAccess.WRITE)
	file.store_string(score)
```

# Getting query parameters

To test save paths locally, you’re going to need the “query parameters” (or URL parameters) that are passed into your game’s URL when it starts. You only ever need to do this for testing locally.

Without this step, the function `generate_data_path` will return an empty string because it would not be able to find a game ID. 

On Dev Portal, go into your game's page. Take the game ID from the address bar:

![347386220-59e62e1b-1250-4ad9-a5bb-02a6b504e318](https://github.com/user-attachments/assets/3a5bcaec-820d-496b-8768-3589566b41fb)

Go to Godot and run your game on localhost. Open the link in the browser. You need to add the following text at the end of this link:

```
?game=<game ID>
```
`<game ID>` should be replaced with the ID you have just copied from the Dev Portal. The address bar should look like this:

![347347811-43259f1f-4db2-4aaa-a845-bafd86a25446](https://github.com/user-attachments/assets/acdd8a91-84f1-4c6f-86ce-9cd2d5f1e7bc)

Then you should reopen the resulting URL.

Now you may go to the developer tools of your browser. Open IndexedDB. Make sure that the files are saved to the correct paths according to the GX.Games format described in the beginning of this article.

![347402595-d3e32c8b-e910-4c9f-b30d-41a7d2871994](https://github.com/user-attachments/assets/5bb04596-cd80-440f-9c61-3329f47f352d)

# Cloud Saves on GX.Games

If the game uses GX.Games-compatible format for the save files, the cloud system will manage the game's state automatically when it is running on its page on GX.Games. You do not need to do anything else on your side.

# Further Reading

Refer to [GxGames API](https://generated-docs.gx.games/godot/) for the detailed explanations of the API.
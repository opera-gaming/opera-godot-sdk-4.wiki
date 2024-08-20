Use `GxGames` singleton to access the platform API.

# Identifying the current challenge

Create a new node and add it into your active scene. Add the following code to it:

```python
func _ready():
	print('Current challenge ID: ' + GxGames.get_query_param('challenge'))
```

The function `_ready` will be executed by Godot on starting the scene. The code inside this function gets the ID of the current challenge and prints it into the console.

# Getting query parameters

To test your challenges locally, you’re going to need the “query parameters” (or URL parameters) that are passed into your game’s URL when a challenge is activated. You only ever need to do this for testing challenges locally, and GX.Games provides you with these parameters to make testing easier.

On Dev Portal, go into your challenge’s details and activate your “private challenge page”. This will show "query parameters" with a copy icon next to it. You can click to copy the challenge parameters to your clipboard.

![347360679-04bfe039-2e26-48b7-8381-4e80f7cb3972](https://github.com/user-attachments/assets/8c600ecb-82e9-4574-8059-39ce30fe8fdf)

The copied text will be similar to this:

```
?game=a47df7fc-4df2-45c1-90bd-76903645b094&track=13813ccd-0dda-41b6-900c-e8e2691e6430&challenge=c92f5e78-a380-49b4-8e22-d98997f558b7
```

These are simple URL parameters that include your game, track and challenge IDs and can be retrieved in-game using the methods of `GxGames` singleton.

# Activating a challenge locally

Go to Godot and run your game on `localhost`. Open the link in the browser. You simply need to paste your copied query parameters at the end of this link, making sure that the parameters start with a question mark (?), and then open the resulting URL.

Your final URL will look something like this:

![347362139-fbed4333-db69-40e3-9f3a-f022630c5961](https://github.com/user-attachments/assets/6d4dd07a-a35a-424c-9284-717f005fa643)

When the game starts, it will now detect the challenge ID given in the URL and print the challenge ID in the browser console of the developer tools.

# Submitting Challenge Score

In this chapter we will use the following members of `GxGames` class:
```python
# Submit the new score.
GxGames.challenge_submit_score()

# A signal which is emitted when the score submitting process is completed.
GxGames.submit_score_completed
```

Add the button to the scene and connect it with the our script. Godot should create the new method for you:

```python
func _on_button_button_up():
	pass
```

Let's write a code to submit a score on pressing this button:

```python
func _on_button_button_up():
	# A new score. It's just constant in this example for simplicity.
	var new_score = 777
	
	GxGames.challenge_submit_score(new_score)
```

Note that it is not necessary to specify the challenge ID for `challenge_submit_score`. In this case, this method simply uploads the given score to whichever challenge is currently active.

_Make sure that this code runs only once when your game loop ends and is not constantly being executed in every frame!_

# Testing Score Submitting

The code above enters the new score into the challenge’s leaderboard; so go ahead and test your game locally (make sure to add the query parameters!) and submit your challenge score.

Go to GX.Games or GX.Dev and log in. Authorization is necessary to associate the new score with a player's account.

Run your game and press the button which submits the score. You can now open your private challenge page and see the leaderboard at the bottom, which will include the scores you submitted while testing locally. You can also upload your game to GX.Games and try the functionality on the game's page.

# Using a Signal to Handle the Score Submission Response

When you submit the score, the plugin sends an HTTP request to the server. After a while the game receives a response. You may want to handle it as well. It could be handy if you want to let user know immediately whether the new score is best or not.

Let's go to the `_ready` function of our script and add some more code to it:

```python
func _ready():
	print('Current challenge ID: ' + GxGames.get_query_param('challenge'))
	GxGames.submit_score_completed.connect(on_submit_score_completed)
```

As you can see, we have connected the signal with a function `on_submit_score_completed`. It does not exist yet, let's add it:

```python
func on_submit_score_completed(
	data: GxGamesSubmitScoreData,
	ok: bool, 
	error_codes: Array # of String
) -> void:
	print("Score submitted. OK: " + str(ok) + "; error_codes: " + str(error_codes))
	
	if data:
		print("Is new best score: " + str(data.newBestScore))
```

This function simply checks if the score submission was successful or not. It also writes in the console whether the new score is the new best. You may do whatever you want with this data. For example, you may show a colourful banner with congratulations to the new recordman :)

# Passing Different Scores to Different Challenges

You may want to send different values depending on the active challenge. Assume that you created the following two challenges:
* **Fastest Level Completion**. The winner is the one who passes the level faster than everyone else.
* **Highest Points**. The winner is the one who earns the most points.
So we need to detect the active challenge and send either time or points depending on its ID.

Let's add two constants to the node script:

```python
# Replace "..." with the actual IDs of the challenges.
var FASTEST_CHALLENGE_ID = "..."
var HIGHEST_POINTS_CHALLENGE_ID = "..."
```

Now we need two functions to extract the necessary data. The first one extracts the time spent by the player. The second one extracts the points earned by him/her. The body of the functions is very game-specific so it's omitted:

```python
func get_time():
	# Add the code which extracts the time taken by the player to complete the level.

func get_points():
	# Add the code to get the player's points.
```

Add the function which should be invoked on the level completion. We will submit different values depending on the active challenge. If the current challenge is "Fastest Level Completion", we will submit the time. If the challenge is "Highest Points", we will submit the points.

```python
func submit_score_on_level_completed() -> void:
	var active_challenge_id = GxGames.get_query_param('challenge')
	
	match active_challenge_id:
		FASTEST_CHALLENGE_ID:
			GxGames.challenge_submit_score(get_time())
		HIGHEST_POINTS_CHALLENGE_ID:
			GxGames.challenge_submit_score(get_points())
```

# Advanced Challenges

GX.Games API allows you to implement more functionality inside your game: to get the current global and personal scores, create leaderboards, indicate profile information (like user's name or avatar) etc. Refer to [GxGames API](https://github.com/opera-gaming/opera-godot-sdk-4/wiki/GxGames-API) for more details.
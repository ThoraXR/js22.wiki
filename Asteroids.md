## Html

```
<!DOCTYPE html>
<html>

<head>
    <script src="prufa.js"></script>
</head>

<body>
    <div id="game"></div>

    <script>
        var game = new Game(document.getElementById('game'));
        game.start();

        window.addEventListener("keydown", function keydown(e) {
            var keycode = e.which || window.event.keycode;
            if (keycode === 37 || keycode === 38 || keycode === 39 || keycode === 40 || keycode === 32) {
                e.preventDefault();
            }
            game.keyDown(keycode);
        });
        window.addEventListener("keyup", function keyup(e) {
            var keycode = e.which || window.event.keycode;
            game.keyUp(keycode);
        });

        document.addEventListener("keydown", function(e) {
            if (e.key === "Enter") {
                toggleFullScreen();
            }
        }, false);
    </script>
</body>

</html>
```


## Js
```

```
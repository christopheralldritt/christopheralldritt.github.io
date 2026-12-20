# Get off my car

A silly first-person driving game. You only went out for milk, so why does everyone in town want you out of the car?

Six story levels, a T-shirt cannon, and one very loud octopus. Plays in the browser on a phone or a computer.

## Play

Open the GitHub Pages link for this repository.

To run it on your own computer, start a small web server in this folder and open http://localhost:8000. Opening `index.html` directly also works, but the characters will have no voices.

    python3 -m http.server 8000

## Controls

| | Phone | Computer |
|---|---|---|
| Drive or run | Left thumb | W A S D |
| Look and aim | Right thumb | Mouse |
| Fire a free T-shirt | Red button | Click |
| Honk | Yellow button | Space |
| Get in or out of a car | On-screen button | E |

Swerve to fling people off the doors. Brake hard to throw them off the hood. Honk at the octopus.

## Files

- `index.html`: the whole game
- `voices.mp3`: the character voices

## Credits

- 3D graphics: [three.js](https://threejs.org) (MIT license)
- Character voices are computer-generated with a model trained on [LibriTTS-R](https://www.openslr.org/141/) (CC BY 4.0)
- Made with Claude

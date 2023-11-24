Welcome to the tic-tac-toe wiki!

Features
- Den räknar resultat för X och O.

```
  if (line.equals("XXX")) {
                JOptionPane.showMessageDialog(null, "Spelare X vann!");
                //uppdaterar counter och ändrar text i label.
                x++;
                scoreX.setText("Spelare X:  " + x);
                reset();
                return;
            } else if (line.equals("OOO")) {
                JOptionPane.showMessageDialog(null, "Spelare O vann!");
                //uppdaterar counter och ändrar text i label.
                o++;
                scoreO.setText("       Spelare O:  " + o);
                reset();
                return;
            }
        }

```
- Random spelare börjar.
```
   public void startSpelare() {
        if (random.nextBoolean()) {
            spelareX = true;
            TurnStarter.setText("SPELARE X BÖRJAR");
        } else {
            spelareX = false;
            TurnStarter.setText("SPELARE O BÖRJAR");
        }
    }
```
[Program](https://github.com/MohammedMohammed2/tic-tac-toe)
# Lab 16: Animation

Make a new app.

## Step 1 — Build the layout first

Replace everything in `ContentView.swift` with this.

```swift
import SwiftUI

struct ContentView: View {

    var body: some View {
        VStack {

            Text("Problem 1")

            Spacer()

            Text("Problem 2")

            Spacer()

            Text("Problem 3")

            Spacer()

            Text("Problem 4")

            Spacer()

        }
    }
}
```

---

# Problem 1 — Bouncing Ball

### A. Type it in

Add you @State variables:

```swift
@State var x_pos: CGFloat = 50
@State var y_pos: CGFloat = 50
```

Now below `Text("Problem 1")`, add this :

```swift
// Let's create a bounce animation.
let bounce = Animation
    .spring()
    .repeatForever(autoreverses: true)

Circle()
    .frame(width: 30, height: 30)
    .foregroundStyle(.blue)
    .position(x: x_pos, y: y_pos)

    // this frame is the box the ball moves inside
    .frame(width: 200, height: 200)
    .background(Color.gray.opacity(0.15))
    .clipShape(RoundedRectangle(cornerRadius: 12))

    .animation(bounce, value: y_pos)
    .onAppear {
        y_pos = 150
    }
```

**Run it.**  What happens?

### B. Try other animations

Swap `.spring()` for each one below. Run it each time and watch.

`.linear(duration: 2.0)` 

`.easeIn(duration: 2.0)` 

`.easeOut(duration: 2.0)` 

`.easeInOut(duration: 2.0)` 

`.spring()` 


### C. Make it move diagonally

Right now it only goes up and down. Make it travel **across** as well, on a diagonal.

**Hint:** `.animation` only watches one thing. That one thing is allowed to be an **array**.

_______________________________________________________________

---

# Problem 2 — The Growing Button

### A. Type it in

Add the @State variable:

```swift
@State var growAmount: CGFloat = 1
```

Below `Text("Problem 2")`, add this:

```swift
// Here's a springy growth animation
let grow = Animation.spring(duration: 0.4)

Button("Tap Me!") {
    growAmount += 0.5

    if growAmount >= 3 {
        growAmount = 1
    }
}
.padding(50)
.background(Color.blue)
.foregroundStyle(Color.white)
.clipShape(.circle)
.scaleEffect(growAmount)
.animation(grow, value: growAmount)
```

**Run it.** What happens?

### B. Make it change color too

Right now it is always blue. Make the color **change when you tap it**.

**Hint:** A color can live in a `@State` just like a number: `@State var myColor = Color.blue`


---

# Problem 3 — Spinning Square

### A. Type it in

Add the @State variable:

```swift
@State var angle = 0.0
```

Below `Text("Problem 3")`, type this:

```swift
// here's a spin animation
let spin = Animation
    .linear(duration: 3.0)
    .repeatForever(autoreverses: false)

Rectangle()
    .frame(width: 100, height: 100)
    .foregroundStyle(Color.blue)
    .rotationEffect(.degrees(angle))
    .animation(spin, value: angle)
    .onTapGesture {
        angle = 360
    }
```

**Run it.** Tap the square. What happens?

### B. Change the speed and direction.

Figure out how to change the speed to make it spin faster/slower.
Figure out how to get it spin in both directions, clockwise and counterclockwise.


---

# Problem 4 — Make your own!

Below `Text("Problem 4")` type this:

```swift
Capsule()
    .frame(width: 160, height: 60)
    .foregroundStyle(.purple)
```

Add a `@State`, an `Animation`, and a modifier that uses your `@State`.

Pick something to animate:

| Modifier | What it does |
|---|---|
| `.opacity(fade)` | fades in and out |
| `.scaleEffect(size)` | grows and shrinks |
| `.rotationEffect(.degrees(a))` | spins |
| `.offset(x: a, y: b)` | slides |
| `.foregroundStyle(myColor)` | changes color |

Should it start by itself (`.onAppear`) or wait for a tap (`.onTapGesture`)? ____________________




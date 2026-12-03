# Lab 17: Structs

Make a new app.

**This lab builds one app.** Each problem changes the app you already have. Do not start over.

---

# Problem 1 — One Card

### A. Type it in

Replace everything in `ContentView.swift` with this.

```swift
import SwiftUI

struct Card {
    var question: String
    var answer: String
}

struct ContentView: View {

    @State var card = Card(question: "2 + 2", answer: "4")

    var body: some View {
        VStack {
            Text(card.question)
                .font(.largeTitle)

            Text(card.answer)
                .font(.title)
                .foregroundStyle(.gray)
        }
        .frame(width: 200, height: 120)
        .background(Color.blue.opacity(0.15))
        .clipShape(RoundedRectangle(cornerRadius: 12))
    }
}
```

**Run it.** What happens?

`struct Card` goes **above** `struct ContentView`, not inside it.

A `Card` holds two things at once. You get at them with a dot: `card.question` and `card.answer`.

### B. Change the card

Change the question and the answer to something else.

### C. Add a third thing to a Card

Add this line inside `struct Card`:

```swift
    var subject: String
```

**Run it.** You get an error. What does it say? ______________________________________

Fix the error, then show the subject on the card.

**Leave `subject` in.** Every card keeps it from here on.

---

# Problem 2 — A Whole Deck

### A. Type it in

Replace your `@State var card` line with this:

```swift
    @State var cards = [
        Card(question: "2 + 2",            answer: "4",     subject: "Math"),
        Card(question: "Capital of France", answer: "Paris", subject: "Geography"),
        Card(question: "H2O",               answer: "Water", subject: "Science")
    ]
```

Replace the whole `VStack` in `var body` with this:

```swift
        VStack(spacing: 15) {
            ForEach(0..<cards.count, id: \.self) { i in

                VStack {
                    Text(cards[i].subject)
                        .font(.caption)
                        .foregroundStyle(.blue)

                    Text(cards[i].question)
                        .font(.title)

                    Text(cards[i].answer)
                        .foregroundStyle(.gray)
                }
                .frame(width: 200, height: 110)
                .background(Color.blue.opacity(0.15))
                .clipShape(RoundedRectangle(cornerRadius: 12))

            }
        }
```

**Run it.** What happens?

### B. Add a fourth card

Add one more card to the list.

How many new rows of card-drawing code did you have to write? ____________

### C. Count them

Above the `ForEach`, add a line that says how many cards there are.

**Hint:** `cards.count`

---

# Problem 3 — Tap to Show the Answer

### A. Type it in

Add this @State variable:

```swift
    @State var flipped = false
```

**Find these two lines** inside the card:

```swift
                    Text(cards[i].answer)
                        .foregroundStyle(.gray)
```

**Replace them with this:**

```swift
                    if flipped {
                        Text(cards[i].answer)
                            .foregroundStyle(.gray)
                    } else {
                        Text("?")
                            .foregroundStyle(.gray)
                    }
```

**Add this** right after the `.clipShape(RoundedRectangle(cornerRadius: 12))` line:

```swift
                .onTapGesture {
                    flipped.toggle()
                }
```

**Run it.** Tap **one** card. What happens to the others? ____________________________

Why? _________________________________________________________________________

### B. Fix it — give every card its own answer

There is only one `flipped` in the whole app, so every card shares it.

Each card needs its **own**. Put it inside the Card:

```swift
struct Card {
    var question: String
    var answer: String
    var subject: String
    var flipped: Bool
}
```

Now fix the three things that broke:

1. Every `Card(...)` in your list needs `flipped: false`
2. `if flipped` becomes `if cards[i].flipped`
3. `flipped.toggle()` becomes `cards[i].flipped.toggle()`

Delete the `@State var flipped` line. You do not need it any more.

**Run it.** Each card should now flip on its own.

---

# Problem 4 — Flip It

### A. Type it in

Add these two lines to the card, right after `.clipShape(...)`:

```swift
                .rotation3DEffect(
                    .degrees(cards[i].flipped ? 180 : 0),
                    axis: (x: 0, y: 1, z: 0)
                )
                .animation(.easeInOut(duration: 0.4), value: cards[i].flipped)
```

`cards[i].flipped ? 180 : 0` means: if it is flipped use 180, otherwise use 0.

**Run it.** Tap a card. What happens?

### B. The answer is backwards

The card turned all the way over, so the answer is now facing away from you.

Fix it. **Hint:** a `Text` can be rotated too. ________________________________________

### C. Change the flip

Try each of these on its own. Run it each time.

`axis: (x: 1, y: 0, z: 0)`

`axis: (x: 0, y: 0, z: 1)`

`duration: 2.0`

`.spring()` in place of `.easeInOut(duration: 0.4)`

**Now change more than one at a time.** All three axis numbers can be set at once, and they do not have to be 1 or 0.

`axis: (x: 1, y: 1, z: 0)`

`axis: (x: 1, y: 0.5, z: 1)`

Try at least three of your own, changing the duration as well.

Which one did you like the most? ______________________________________________

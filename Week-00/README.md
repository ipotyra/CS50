# Week 00 - Scratch (CS50 Introduction)

## About
This was CS50's "Day 0" project — a "choose your own adventure" assignment 
in Scratch, before starting Python. I built a food truck scene that only 
sells waffles.

**Project link:** https://scratch.mit.edu/projects/1364781373/

## Sprites used
- **Cat** — moves toward the Food Truck
- **Food Truck** — asks the Cat if it wants a waffle
- **Bear** — appears when the order is denied

## How it works
1. When the green flag is clicked, the Food Truck greets and moves until 
   it touches the Cat
2. The Food Truck asks: "Unfortunately, we don't sell ice cream, only 
   waffles. Would you like one?"
3. The user's answer is stored in the variable `response_cat`
4. **If the answer is "yes":** the Food Truck reacts positively
5. **Otherwise:** the Food Truck reacts negatively and broadcasts a 
   message that makes the Bear appear

## CS50 requirements covered
- ✅ At least 2 sprites (Cat, Food Truck, Bear)
- ✅ At least 3 scripts
- ✅ Variable (`response_cat`)
- ✅ Loop (`repeat until` touching the other sprite)
- ✅ Conditional (`if/else` comparing the answer)
- ✅ Broadcast (communication between sprites)
- ⚠️ **Pending:** custom block still has the default name and no input — 
  needs to be fixed

## What I learned
- How to use multiple sprites and coordinate them using broadcast messages
- How to use `ask and wait` to capture user input
- How to use conditionals, loops, and variables together in a visual 
  programming environment
- Submitted via `submit50`, CS50's official submission system (separate 
  from this personal repository)

# Exploding/Vanishing Gradients
## My gradient exploded/vanished late in training
1. Try lowering the learning rate.
2. Try checking the Clip Gradients checkbox and using an positive integer clipping norm.
3. Try checking the Clip Gradients checkbox and using 0 as the clipping norm.
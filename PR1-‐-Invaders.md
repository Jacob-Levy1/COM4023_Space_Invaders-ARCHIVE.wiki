# Invader Implementation
This page covers the planning, implementation, and testing of the array of invaders for space invaders. 

## Logic 
## Design
### Invader Speed
<!---
(y=\frac{4x^{2}-8nx+5n^{2}-2n+1}{\left(n-1\right)^{2}}\left\{0\le x\le55\right\})
-->
$$y = \frac{4x^{2} - 8nx + 5n^{2} - 2n + 1}{(n - 1)^{2}} \quad \{0 \le x \le n\}$$
where n is the total number of invaders and the x is the current number of invaders and the y is the speed multiplier.
This equation I found online and convert into code
<img width="959" height="1441" alt="image" src="https://github.com/user-attachments/assets/4d208435-c4f8-4aa8-9cdd-74d784a675b6" />

## Development 
# Relevant Files
# Testing Plan
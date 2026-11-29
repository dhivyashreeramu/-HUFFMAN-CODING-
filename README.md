### EXPERIMENT 11 –Record-IMPLEMENTATION OF HUFFMAN CODING
### Name: DHIVYASHREE R  
### Register Number: 212225040077

## Aim

To implement Huffman coding to compress the data using Python.

## Software Required

1. Anaconda – Python 3.7
2. Jupyter Notebook

## Algorithm

**Step 1:** Get the input string.

**Step 2:** Calculate the frequency of occurrence of each character in the input string.

**Step 3:** Create tree nodes for each character with its frequency.

**Step 4:** Sort the nodes based on frequency and repeatedly combine the two nodes with the smallest frequencies to create a Huffman tree.

**Step 5:** Generate Huffman codes by assigning 0 to the left branch and 1 to the right branch. Print each character and its Huffman code.

## Program

```python
# Step 1: Get the input string
input_string = "DHIVYASHREE R"

# Step 2: Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:

    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print characters and Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

### Output


<img width="386" height="222" alt="image" src="https://github.com/user-attachments/assets/29a06914-407f-4af5-90aa-b9ea1a3819b7" />


## Result

Thus, the Huffman coding algorithm was successfully implemented to compress the data using Python programming.

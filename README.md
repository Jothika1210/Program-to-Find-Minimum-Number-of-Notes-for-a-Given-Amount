# Program-to-Find-Minimum-Number-of-Notes-for-a-Given-Amount
def no_notes(a):
    Q = [500, 200, 100, 50, 20, 10]  # Available denominations
    x = 0  # Counter for notes

    for q in Q:
        x += a // q      # Number of notes of this denomination
        a = a % q        # Remaining amount

    if a > 0:            # If some amount cannot be given using these notes
        return -1
    return x

# Test cases
print(no_notes(500))   # Should return 1
print(no_notes(560))   # Should return 2 (500+50+10)
print(no_notes(575))   # Should return -1 (cannot give 5 using these denominations)
output
1
3
-1

# square-root-of-number
x = int(input("Enter a number: "))
if x < 2:
    print("square root =", x)
else:
    left = 2
    right = x // 2
    while left <= right:
        mid = left + (right - left) // 2
        n = mid * mid
        if n > x:
            right = mid - 1
        elif n < x:
            left = mid + 1
        else:
            print("square root =", mid)
            break
    else:
        print("square root =", right)

# write a program to accept two nuumber for user , calculate the sum and display the same.

# num1 = int(52)
# num2  = int(85)
# sum = num1 + num2
# print("sum of two numbers is:",sum)

# a = input("enter number one")
# b = input("enter number two")
# sum = int(a) + int(b)
# print("sum of two number is",sum)

## Write a program to accept the weight of 3 persons, calculate the total weight,
# determine the average weight and display these details.

# a = input("enter frist person weight")
# b = input("enter second person weight")
# c = input("enter third person weight")
# sum = int(a) + int(b) + int(c)
# avd = sum / 3
# print("sum 3 persons is ",sum,"average 3 persons",avd)

## Write a program to accept the following details of an employee: empno, name and monthly salary;
# calculate the yearly salary and display the result.

# empno = int(input("enter the employee no "))
#ename = str(input("enter the employee name "))
# esalary = float(input("enter the monthly salary "))
# ysalary = esalary*12
# print("hello mr/miss ",ename,"your employee no",empno,"your monthly salary ",esalary,"and your yearly salary is",ysalary)

##    Write a program to accept two numbers from the user, swap their values and display the result.

# a = int(input("enter value of a  "))
# b = int(input("enter value  of  b " ))
# print(a)
# print(b)
# temp = a
# a = b
# b = temp
# print("value of a after swap ",a)
# print("value of b after swap ", b )
## swap without temp number

# c = int(input("enter value of c "))
# d = int(input("enter value of c "))
# print(c)
# print(d)
# c = c + d
# d = c - d
# c = c - d
# print("value of c after swap ",c)
# print("value of d after swap ", d)

## Write a program to accept the principal amount, rate of interest, time and calculate the simple interest.

# amount = float(input("enter  given amount  "))
# rate = float(input("enter rate of interest   "))
# time = float(input("enter time give amount "))
# si = amount*rate*time / 100
# print("simple interest of given amount is ",si)

##   Write a program to accept a number, if it is negative then covert it to a positive number.

# nmb = int(input("enter of value number 1 "))
# print(abs(nmb))

##  Write a program to accept the billing amount,
# if it is > 6000 then give a discount of 10% and display the net amount.

# amount = float(input("enter the billing amount "))

# if(amount>0):
#    if amount<=5000:
#        dis = 0.10 * amount
#    elif amount<=10000:
#        dis = 0.15 * amount
#   elif amount<15000:
#        dis = 0.20 * amount
#    elif amount<=25000:
#        dis = 0.25 * amount
#   else:
#        dis = 0.5 * amount
#    print("discount amount ",dis)
#    print("total to be paid by customer ",amount - dis)
# else:
#    print("invaild amount ")

# The Sports Club registration form has the following details: name, mobile number and age.
# Per the membership policy, the person should be at least 18 years old to become a member.
# Write a program to accept the details mentioned above;
# if the age is >18 years then display the entered details with a congratulatory message,
# else the following message should be displayed “Sorry! You need to be at least 18 years old to get membership.

# name = str(input("entrt the your full Name "))
# phone = int(input("enter the your full moblic number "))
# age = int(input("enter your ages "))
# if age < 18:
#    print("Sorry! You need to be at least 18 years old to get membership.")
# else:
#   print("Congratulations",name," for your successful registration.")


##   Write a program to accept a number from the user and determine whether it is even or odd.

# num = int(input("enter the number"))
# if num%2 == 0:
#    print("enter number is even")
# else:
#    print("enter number is odd ")

##   Write a program to accept two numbers from the user and determine bigger of the two.

# num1 = int(input("enter the number"))
# num2 = int(input("enter the number"))
# if num1>num2:
#    print(num1," is bigger number")
# else:
#    print(num2, "biggest number")

##  Write a program to accept two numbers num1 and num2; when one is subtracted from the other,
## the result should always be a positive number.

# num1 = int(input("enter the number 1 "))
# num2 = int(input("enter the number 2 "))
# res = num1 - num2
# print("the result of numbers",abs(res))

##  In a shopping mall, privileged customers (if they have a membership card) are being given a 10%
## discount on the billed amount, and the others are being given a 3% discount.
## Write a program to accept the billing amount and confirm the membership card from the customer;
## #calculate and display the net amount to be paid by the customer.

# bill = int(input("enter the amount "))
# user_input = input("Do you have membership in mall (y/n)")
# if user_input == 'y':
#    dis = 0.10 * bill
#    net_bill = bill - dis
#    print("Thank you! Your total bill amount is Rs",bill, "discount is Rs ",dis,
#          " and net amount payable is Rs" ,net_bill)
# elif user_input =='n':
#    dis = 0.03 * bill
#    net_bill = bill - dis
#    print("Thank you! Your total bill amount is Rs",bill, "discount is Rs ",dis,
#          "and net amount payable is Rs" ,net_bill)
# else:
#    print("enter vail info")

##  Write a program to accept 3 numbers from the user and find the biggest of them.

# num1 = int(input("Enter The  Number 1 "))
# num2 = int(input("Enter The Number 2 "))
# num3 = int(input("Enter The Number 3 "))
# if num1 > num2:
#    print(num1," is bigger of given numbers ")
# elif num2 > num3:
#    print(num2," is bigger of given numbers")
#else:
#    print(num3," is bigger of given number ")

##  Write a program to accept the marks scored in three subjects;
## determine the sum and average of the entered marks.
## Grade is awarded based on following criteria.

# subject1 = int(input("Enter The first subject "))
# subject2 = int(input("Enter The second subject "))
# subject3 = int(input("Enter The third subject "))
# Total = subject1 + subject2 + subject3
# avg = Total / 3
# print("Total" ,Total)
# print("avg" ,avg)
# if avg <= 35:
#    print("Grade D")
# elif avg <= 60:
#     print("Grade B")
# else:
#    print("Grade A")

## Write a program to generate the first 'N' natural numbers. Accept the value of 'N' from the user.

# num = int(input("Enter The Number "))
# for i in range(1, num + 1):
#    print(i, end=" ")

## Write a program to accept a number and determine whether it is a prime number or not.

# num = int(input("enter the any  number "))
# if num > 1:
#  for i in range(2,num):
#    if (num % i ) == 0:
#        print(num,"is the not number ")
#        break
#  else:
#     print(num, "is the prime number ")
# else:
#    print(num, "is the not prime number ")

## Write a program to generate the first 'N' natural numbers and print them in descending order.

# num = int(input("Enter The Number "))
# for i in range(num, 0,- 1):

#     print("The first  natural numbers in descending order are",i)

##  Write a program to accept the lower bound number and
## the upper bound number from the user and print the prime numbers between them.

# lower_num=int(input("Enter the lower number  "))
# upper_num=int(input("Enter the upper number  "))
# print("prime number between" , lower_num,"and", upper_num,"are")
# for num in range(lower_num ,upper_num+1):
#    if num > 1:
#        for i in range(2,num):
#            if(num % i) == 0:
#                break
#        else:
#            print(num,end=' ')


## Write a program to accept a number and print the Fibonacci series up to the entered number.

# num = int(input("Enter the fibonacci  number  "))
#n1,  n2 = 0 , 1
#count = 0
#if num <= 0:
#    print("please enter the positive number ")
#elif num == 1:
#     print("Fibonacci sequence upto",num,":: ")
#    print(n1)
# else:
#    print("Fibonacci sequence ")
#    while count < num:
#        print(n1, end=' ')
#       nth = n1 + n2
#        n1 = n2
#        n2 = nth
#        count += 1


##  Write a program to accept a number from the user and print its multiplication table (upto “times 10”).

# num = int(input("Enter the numbrs  "))
# for i in range(1,11):
#    print(num,'x',i,'=',num*i)

## Write a program to accept a number and find its factorial

# num = int(input("Enter the number  "))
# factorial = 1
# if num <= 0:
#    print("sorry factorial does not exists for negative numbers ")
# elif num == 1:
#    print("the factorial of 0 is 1 ")
# else:
#    for i in range(1, num + 1):
#        factorial = factorial * i
#    print("the factorial ",num,"is",factorial)


##   Write a program to accept a number “n” from the user;
## then display the sum of the series 1+1/2+1/3+……….+1/n.

# num = int(input("Enter the number  "))
# sum1 = 0
#for i in range(1,num+1):
#    sum1 = sum1+(1/i)
#    print("the sum series is ",round(sum1,2))

##   Write a program to accept a number “n” from the user; then display the series 1,3,5,7,9,…,n
## and find the sum of the numbers in this series.

# num = int(input("Enter the nth number  "))
# sum = 0
# i = 1
# while(i<=num):
#    sum+=i
#    i+=2
# print("The sum series number is  ",sum)

## Write a program to accept a number “n” from the user;
##  find the sum of the series 1/23+1/33+1/43……..+1/n3

# num = int(input("Enter the number "))
# sum = 0
# for i in range(2,num+1):
#     sum += 1/(i**3)
# print("The sum of series is ",sum)


#####  1
     # 2 3
     # 4 5 6 7
     # 8 9 10 11

# num = int(input("Enter the number  "))
# count = 1
# for i in range(1,num+1):
#     for j in range(i):
#           print(count,end=' ')
#           count += 1
#     print("")

##  1 2 3
##  4 5 6
##  7 8 9
# n = 3
# count = 1

# for i in range(n):
#    for j in range(n):
#        print(count, end=" ")
#        count += 1
#    print("")

# 1
# 1 2
# 1 2 3
# 1 2 3 4
# 1 2 3 4 5
# n = 5
# for i in range(1, n+1):
#    for j in range(1, i+1):
#        print(j, end=" ")
#    print("")

# 1 2 3 4 5
# 1 2 3 4
# 1 2 3
# 1 2
# 1
# n = 5
# for i in range(n, 0, -1):
#    for j in range(1, i+1):
#        print(j, end=" ")
#    print("")

# 1
# 1 2 1
# 1 2 3 2 1
# 1 2 3 4 3 2 1
# 1 2 3 4 5 4 3 2 1
# n = 5
# for i in range(1, n+1):
#     for j in range(1, i+1):
#         print(j, end=" ")
#     for j in range(i-1, 0, -1):
#         print(j, end=" ")
#     print("")


# 19 38 57
# 76 95 114
# 133 152 171

# n = 3
#start = 19
#for i in range(n):
#    for j in range(n):
#        print(start, end=" ")
#        start += 19
#    print("")
#    start = start - (2 * n - 2) + 4

# A B C
# D E F
# G H I

# n = 3
# start = 65
# for i in range(n):
#    for j in range(n):
#        print(chr(start), end=" ")
#        start += 1
#    print("")

# 19 0 0
# 0 19 0
# 0 0 19
# n = 3


# for i in range(n):
#    for j in range(n):
#        if i == j:
#            print(19,end=" ")
#        else:
#            print(0,end =" ")
#    print('')

#
#       * * * * * * * * *
#             *
#             *
#             *
#             *
#             *
#       * * * * * * * * *

# n = 7
# for i in range(n):
#     if i == 0 or i == n-1:
#         print(" *" * n)
#     else:
#         print( "     *     " + "" *(n*3) )


# @ @ @ @
# @     @
# @ @ @ @
# @     @
# @     @

# n = 7
# for i in range(n):
#    for j in range(n):
#        if i == 0 or i == 3 or j == 0 or j == n-1:
#            print(" @", end="")
#        else:
#            print("  ",end="")
#    print('')

# * * * * * * *
#             *         *
#             *         *
#             *         *
# * * * * * * * * * * * *
# *           *
# *           *
# *           *
#             * * * * * * *
# n = 7
# for i in range(n):
#    if i == 0 or i == n//2:
#        print("* " * (n))
#    elif i < n//2:
#        print(" " * ((n//2)+1), end="")
#        print("*", end="")
#        print(" " * (n-4), end="")
#        print("*")
#   else:
#        print("* " * (n//2 + 1))
#        print(" " * (n-4), end="")
#        print("*")


#  Write a program to find the biggest, smallest and sum of the elements in the given 3 X 3 matrix.
#
# 5 6 7
# 4 5 6
# 5 6 7

# matrix = [[5, 6, 7], [4, 5, 6], [5, 6, 7]]

# biggest = float("-inf")
# smallest = float("inf")
# sum = 0

# for row in matrix:
#    for element in row:
#        if element > biggest:
#            biggest = element
#        if element < smallest:
#            smallest = element
#        sum += element

# print("Biggest Element:", biggest)
# print("Smallest Element:", smallest)
# print("Sum of all Elements:", sum)



# 1 2 3 4 5
# 5 1 2 3 4
# 4 5 1 2 3
# 3 4 5 1 2
# 2 3 4 5 1


# matrix = [  [1, 2, 3, 4, 5],
#   [5, 1, 2, 3, 4],
#   [4, 5, 1, 2, 3],
#   [3, 4, 5, 1, 2],
#  [2, 3, 4, 5, 1]
# ]

# sum_of_elements = 0
# minimum = matrix[0][0]
# maximum = matrix[0][0]

# for i in range(len(matrix)):
#     for j in range(len(matrix[i])):
#         element = matrix[i][j]
#        sum_of_elements += element
#         if element > maximum:
#             maximum = element
#         if element < minimum:
#             minimum = element

# print("Sum of elements:", sum_of_elements)
# print("Minimum element:", minimum)
# print("Maximum element:", maximum)



# 1 2 3 4
# 5 6 7
# 8 9
# 10

# matrix = [[1, 2, 3, 4], [5, 6, 7], [8, 9], [10]]

# biggest = float('-inf')
# smallest = float('inf')
# sum = 0

# for sub_list in matrix:
#    for num in sub_list:
#        if num > biggest:
#            biggest = num
#        if num < smallest:
#            smallest = num
#        sum += num

# print("Biggest:", biggest)
# print("Smallest:", smallest)
# print("Sum:", sum)




##  Write a program to accept a number from the user and count the number of digits in the number.
# num = int(input("Enter the numbers  "))
# count = 0
# while(num>0):
#        count = count+1
#        num=num//10
# print("The number digits in given numbres is  ",count)


## Write a program to accept a number from the user and find the sum of digits in the entered number.

# num = int(input("Enter the number   "))
# totl = 0
# while(num>0):
#         dit = num%10
#         totl = dit + totl
#        num=num//10
# print("The given  number digits  sum of numbers  ", totl)



##    Write a program to accept a number from the user and find the reverse of the entered number.


#  num = int(input("enter the numbers  "))

# rev_number = 0
# while(num>0):
#    remainder = num % 10
#    rev_number =  (rev_number * 10) + remainder

#    num = num //10
#print("The reverse Number is",rev_number)

##    Write a program to accept a number from the user and determine whether it is an Armstrong

# num = int(input("Enter the number  "))
#sum  = 0
# temp = num
# while temp > 0:
#     digit = temp % 10
#     sum += digit ** 3
#    temp //=10
# if num == sum:
#    print(num, "is an Armstrong ")
# else:
#     print(num, "is not Armstrong ")


##    Write a program to accept a number from the user and calculate the sum of digits of the number;
##  repeat the operation till the sum gets to be a single digit number.
# num = int(input("Enter  the number  "))
# total_sum = 0
# step = 1
# condition = True
# while condition :
#     while num:
#         total_sum += num%10
#        num //=10
#        print("step %d sum : %d" % (step, total_sum))
#        num = total_sum
#        total_sum = 0
#        step +=1
#        condition = num > 9





###  Write a program to accept a number from the user and count the number of prime digits.

# num = int(input("Enter a number: "))
# temp = num
# count = 0

# while temp > 0:
#     digit = temp % 10
#     is_prime = True
#     if digit == 0 or digit == 1:
#         is_prime = False
#     else:
#         for i in range(2, digit):
#             if digit % i == 0:
#                 is_prime = False
#                 break
#     if is_prime:
#         count += 1
#     temp //= 10

# print("The number of prime digits in", num, "is", count)








####   Write a program to accept a number and find the factorial of the number (using while loop).

# num = int(input("Enter the number  "))
# fact = 1
# while num > 0:
#    fact *= num
#    num -= 1
# print("The factorial number ",num,"is ",fact)



##  .   Write a program to accept a four digit number from the user and display its denomination.

# notes = [1000, 500, 100, 50, 10, 5, 2, 1]
# note_counter = [0, 0, 0, 0, 0, 0, 0, 0]
# print("Denomination: ")
# num = int(input("Enter the number  "))
# index = 0
# while num > 0 and index < len(notes):
#     if num >= notes[index]:
#         note_counter[index] = num // notes[index]
#         num = num - note_counter[index] * notes[index]
#     index += 1

# for i, j in zip(notes, note_counter):
#     if j > 0:
#         print(f"{j} x {i} = {j * i}")

##     Write a program to accept a five digit number from the user,
##  increment each digit by one and display the number (digit 9 gets incremented to 0).

# num = int(input("Enter the number   "))
# result = 0
# power = 1000
# while num > 0:
#    digit = num % 10+1
#    if digit == 10:
#        digit = 1
#    result = result + digit * power
#    power //= 10
#    num //= 10
# print("Incremented of number  ",result )


##  Write a program to accept 2 numbers “m” and “n” from the user and determine m^n
##  (without using predefined functions)


# m = int(input("Enter m  "))
# n = int(input("Enter n  "))
# result = 1
# while n > 0:
#      result *= m
#      n -= 1
# print(result,"results")

###   Write a program to accept a character from the user and
# check whether it is a vowel or consonant using switch statement.

# ch = input("Enter the character  ")
# if ch.lower() in ['a','e','i','o','u']:
#    print(ch,"is vowel" )
# else:
#    print(ch,"is consonant ")


### Write a program to accept two numbers num1, num2 and an operator.
#   Simulate the calculator using switch statement.


# num1 = int(input("Enter the 1st Operand (num1):"))
# num2 = int(input("Enter the 2nd Operand (num2):"))

# operator = int(input("1. Addition\n2. Subtraction\n3. Multiplication\n4. Division\n5. Modulus\n. Enter the operator (1/2/3/4/5):    "))

# result = 0
# if operator == 1:
#     result = num1 + num2
# elif operator == 2:
#     result = num1 - num2
# elif operator == 3:
#     result = num1 * num2
# elif operator == 4:
#     result = num1 / num2
# elif operator == 5:
#     result = num1 % num2
# else:
#     print("Invalid operator")

# if result != 0:
#     print("Result:", result)



###    Write a program to generate the following output

# 1 2
# 1 3
# 2 1
# 2 3
# 3 1
# 3 2

# for i in range(1, 4):
#     for j in range(1, 4):
#         if i != j:
#             print(i, j)


##    Write a program to add the first 7 terms of the following series using a for loop:
 #    1/1!+2/2!+3 /3!+....

# factorial = 1
# sum = 0
# for i in range(1, 8):
#     factorial *= i
#     sum += i/factorial

# print("The sum of the first 7 terms of the series is", sum)
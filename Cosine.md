Formatting

cos(x,form="rad")

options for form:
"rad","deg","grad"
How It Works?
Taylor Series
Taylor Series to 35 Terms.
Accuracy?
TBA
Code:
def cos(x,form="rad"):
    aConvert(x,form,"rad")
    while x < -1*pi or x> pi:
        x -= 2*pi
    result = 0
    for n in range(0,35):
        result += pow(-1,n)/factorial(2*n) * pow(x,2*n)
    return result

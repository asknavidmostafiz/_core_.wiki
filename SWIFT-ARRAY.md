#### ARRAY FACTS
* ARRAYS ARE ZERO/0 INDEXED
``` swift
//DIFFERENT WAYS TO DECLARE ARRAYS
var myArr = [1,2,3] //type inferencing to Int type Array
var myArr: [Int] //Explicitly typed Int Array
var myArr = [Int]() //Explicitly typed Int Array, rarely used form
var myArr = [Int](repeat: 5, count: 3) // [5,5,5]
//2D ARRAY
var myArr = [[1,2],[3,4]]
print(myArr[1][1]) //OUTPUT: 4
//3D ARRAY
var myArr = [[[1,2],[3,4]],[[5,6],[7,8]]]
print(myArr[1][1][1]) //OUTPUT: 8

//SOME BIF
myArr.count
myArr.isEmpty
//ADD TO THE ARRAY
var myArr = [1,2,3]
myArr.append(4)
print(myArr) //OUTPUT: [1,2,3,4]
//USING +=
myArr += [4,5,6]
print(myArr) //OUTPUT: [1,2,3,4,5,6]
//USING insert()
myArr.insert(67,at:2)
print(myArr) //OUTPUT: [1,2,67,4]
//REPLACE ARRAY ELEMENT
myArr[2] = 69
print(myArr) //OUTPUT: [1,2,69,4]
//REMOVE ARRAY ELEMENTS
myArr.removeAll() //removes all elements
myArr.removeAt(at:2) //removes element at 2
myArr.removeFirst() //removes first element
myArr.removeLast() //removes last element
myArr.removeFirst(:4) //removes first 4 element
myArr.removeLast(:5) //removes last 5 element

//CREATING SUB ARRAY:
//USING RANGE OPERATOR
var subArr = myArr[0
```
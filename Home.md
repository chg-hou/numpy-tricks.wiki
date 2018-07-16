Welcome to the numpy-tricks wiki!

`import numpy as np

n = 3

x = np.array([[1, 2],[ 3,4]])

y = np.transpose( np.broadcast_arrays(np.ones((n,1,1)),x)[1], (1,2,0))

print('x=',x)

print('y=',y)

x[0,0]=9

print('x=',x)

print('y=',y)
`

`x= [[1 2]
 [3 4]]

y= [[[1 1 1]
  [2 2 2]]

 [[3 3 3]
  [4 4 4]]]

x= [[9 2]
 [3 4]]

y= [[[9 9 9]
  [2 2 2]]

 [[3 3 3]
  [4 4 4]]]`
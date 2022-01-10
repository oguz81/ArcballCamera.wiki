
We use quaternions to build an arcball camera. A quaternion is a mathematical number structure which contains three imaginary numbers and one real number. Remember complex numbers now. For example, 5 + 3i. The real part is 5 and imaginary part is 3. A quaternion has another imaginary-like parts with j and k and our number turns to 5 + 3i + 4j + 7k. These imaginary-like parts are called “basic quaternions” and above number is called “quaternion”. If you are a physicist or an engineer you can think a quaternion as a number that consist of a three dimensional vector and a real number.

Arcball
It is called “arcball” because the camera moves on the surface of a ball and draws an arc in every motion which starts from a point to another on the ball. Or you can think that an object inside of a sphere and the camera is in a fixed point on the outside surface of the sphere. Then you rotate the sphere, camera doesn’t move but it can see the object’s rotation and draws an arc on the surface because of sphere’s move.

Rotation with Quaternions
A quaternion can describe a rotation. The vector part describes the rotation axis that the object/camera rotate about and the real part descibes the rotation angle. Now, take a look at some properties of quaternions. We need them.

Assume that we have quaternion q = s +xi + yj +zk .

i2 = j2 = k2 = ijk = -1

ij = k, jk = i, ki = j

ik = -j, kj = -i, ji = -k

We can also represent a quaternion as q = [s, v] with the real number s and the vector part v = xi +yj + zk.


Now that we have a skeleton set up, we need to link the skeleton to the mesh in order to get the mesh to follow the movements of the skeleton. We will implement linear blend skinning in `Mesh::linearBlendSkinning()`.

### Task 3a Naive Linear Blend Skinning

The easiest way to do this is to update each of mesh vertices' positions in relation to the bones (`Joint`s) in the skeleton. You should compute each vertex's position with respect to each joint `j` in the skeleton in `j`'s coordinate frame when no transformations have been applied to the skeleton (bind pose). Then, you should find where this vertex would end up with respect to joint `j` after all of the joints in the skeletons have been transformed if it were to have the same relative position in `j`'s coordinate frame. Also, for this vertex, you should find the closest point on joint `j`'s bone segment (`axis`) and store the distance to the closest point. Structure called `LBSInfo` has been defined for you in `dynamic_scene/mesh.h` to store these information. Now, you can compute the final position of the vertex by doing a weighted average with respect to the inverse distance (closer bones should have more influence on the position of the vertex).

Below we have an equation representation. [[media/task4_dev_eq_images/0080.png|height=12px]] is the new vertex position. [[media/task4_dev_eq_images/0081.png|height=14px]] is the weight metric computed as the inverse of distance between vertex [[media/task4_dev_eq_images/0082.png|height=14px]] and closest point on joint [[media/task4_dev_eq_images/0083.png|height=16px]]. [[media/task4_dev_eq_images/0084.png|height=22px]] is the vertex's position with respect to joint [[media/task4_dev_eq_images/0085.png|height=16px]] after joint's transformations has been applied.

[[media/task4_dev_eq_images/0086.png|height=37px]]

[[media/task4_dev_eq_images/0087.png|height=51px]]

### Task 3b Linear Blend Skinning with Threshold

After you implemented the method in Task 3a, you probably noticed that parts of the mesh that is very far away moves when you move a joint. In part 3b, we will implement a threshold to limit the volume that each joint affects. You should change your code such that when parameter `useCapsuleRadius` is true, you check the distance between the vertex and the closest point on the joint, and if it is more than the joint's capsuleRadius, you do not let that joint affect this vertex.

![Naive Linear Blend Skinning](http://15462.courses.cs.cmu.edu/fall2016content/article_images/26_5.jpg)

<center>Naive linear blend skinning affects other parts of the mesh, not just the leg. Also, the leg does not follow the joint exactly because other joints hold it back.</center>

![Linear Blend Skinning with Threshold](http://15462.courses.cs.cmu.edu/fall2016content/article_images/26_6.jpg)

<center>Linear blend skinning with threshold allows us to better pose our characters.</center>
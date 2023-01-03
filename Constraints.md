# Constraints

Constraints are used to describe specific aspects in the MOSIM environment and are defined in the [Constraints.thrift](https://github.com/dfki-asr/MOSIM/blob/master/Framework-Definition/mmi/constraints.thrift) file. As thrift does not define inheritance, the following trick is utilized. MConstraint is the general class for each constraint. All specific constraints are optional parameters of MConstraint. Hence, if you want to provide a specific constraint, e.g. the MGeometryConstraint, you first need to define a variable _c_specific_ of type MGeometryConstraint and afterwards a second variable _c_container_ of type MConstraint. Afterwards, assign _c_specific_ to the _c_container_.GeometryConstraint optional field. Make sure, that each only a single specific constraint is set for a single general constraint. 

| MConstraint |
| ------- |
| + ID: string <br /> + GeometryConstraint: MGeometryConstraint <br /> + VelocityConstraint : MVelocityConstraint <br /> + AccelerationConstraint : MAccelerationConstraint <br /> + PathConstraint : MPathConstraint <br /> + JointPathConstraint : MJointPathConstraint  <br /> + PostureConstraint : MPostureConstraint <br /> + JointConstraint : MJointConstraint <br /> + Properties: map<string, string> |

<ins> Detailed description of available parameters:
| Parameter Name         | Required | Description                                                                                                  |
|----------------------- |----------|---------------------------------------------------|
| ID                     | x        | Unique id of the constraint.                      |
| GeometryConstraint     |          | An assigned geometry constraint (if defined).     |
| VelocityConstraint     |          | An assigned velocity constraint (if defined).     |
| AccelerationConstraint |          | An assigned acceleration constraint (if defined). |
| PathConstraint         |          | An assigned path constraint (if defined).         |
| JointPathConstraint    |          | An assigned joint path constraint (if defined).   |
| PostureConstraint      |          | An assigned posture constraint (if defined).      |
| JointConstraint        |          | An assigned joint constraint (if defined).        |
| Properties             |          | Optional properties, which can be specified.      |

# Constraint Types
## Basic Constraint Types

The following datatypes are used by several constraints to define intervals, translations and rotations. 

### Interval

MInterval defines min and max boundaries. Boundaries (min, max) can be infinity and -infinity. 

| MInterval |
| ------ |
| +Min: double <br /> +Max: double |

<ins> Detailed description of available parameters: 

| Parameter Name | Required | Description               |
|----------------|----------|---------------------------|
| Min            |  yes     |  Value for min boundary   |
| Max            |  yes     |  Value for max boundary   |
 
Examples for constraint values:
```javascript
new interval_1 = MInterval(0.0, 0.0)
new interval_2 = MInterval(0.0, Infinity)
new interval_3 = MInterval(-Infinity, -4.0)
```

### Interval 3

MInterval3 defines min and max boundaries in a three dimensional coordinate system.

| MInterval3 |
| ------ |
| +X: MInterval <br /> +Y: MInterval <br /> +Z: MInterval |

<ins> Detailed description of available parameters: 

| Parameter Name | Required | Description                              |
|----------------|----------|------------------------------------------|
| X              |  yes     |  Interval in x-axis (right) direction.   |
| Y              |  yes     |  Interval in y-axis (up) direction.      |
| Z              |  yes     |  Interval in z-axis (forward) direction. |


Examples for constraint values:

```javascript
new interval3_1 = MInterval3(interval_1, interval_2, interval_3)
new interval3_2 = MInterval3(interval_1, interval_1, interval_1)
```

### Translation Constraint

Positive and negative extent of the box or ellipsoid along the coordinate axes. 
Translation is defined along the coordinate system axes using right hand rule. Unit = [mm]. May take values of 0 to +-inf. 
If not given intervals [0,0] are assumed.

| MTranslationConstraint |
| ------ |
| +Type: MTranslationConstraintType <br /> +Limits: MInterval3 |

<ins> Detailed description of available parameters: 

| Parameter Name | Required | Description                                         |
|----------------|----------|-----------------------------------------------------|
| Type           |  yes     |  Geometric type of translation. (Box or Ellipsoid)  |
| Limits         |  yes     |  Translation limits along the coordinate system.    |

Examples for constraint values:

```javascript
new trl_constr_1 = new MTranslationConstraint(MTranslationConstraintType.BOX, interval3_1)
```

### Translation Constraint Type

Enumerate type for choosing a translation constraint type.

BOX: Box that is orientated along the xyz-axes.

![cube](https://user-images.githubusercontent.com/3863942/210375519-1099b77b-0fd9-412f-82be-b83cce6e41b8.png)

ELLIPSOID: Ellipsoid that is orientated along the xyz-axes.

![ellipsoid02](https://user-images.githubusercontent.com/3863942/210375562-a30448fb-d466-4b5c-aa95-588ad52acf6e.gif)

| &lt;&lt;enum&gt;&gt; <br /> MTranslationConstraintType |
| ------ |
| +BOX <br /> +ELLIPSOID |


### Rotation Constraint

Rotation is defined along the coordinate system axes using right hand rule. Unit = [rad]. If not given intervals [-inf,inf] are assumed.

| MRotationConstraint |
| ------ |
| +Limits: MInterval3 |

<ins> Detailed description of available parameters: 

| Parameter Name | Required | Description                                         |
|----------------|----------|-----------------------------------------------------|
| Limits         |  yes     |  Rotational limits along the coordinate system.     |

Examples for constraint values:
```javascript
new rot_constr_1 = new MRotationConstraint(interval3_1)
```
## Geometry Constraint
Defines a target area in relation to an object, which will be constrained.

![Bild1](https://user-images.githubusercontent.com/3863942/210373959-3f8bcc24-7981-46eb-8806-4448457d48e4.png)

| MGeometryConstraint |
| ------ |
| +ParentObjectID: string <br /> +ParentToConstraint: MTransform <br /> +TranslationConstraint: MTranslationConstraint <br /> +RotationConstraint: MRotationConstraint <br /> +WeightingFactor: double |

| Parameter Name        | Required | Description                                         |
|-----------------------|----------|-----------------------------------------------------|
| ParentObjectID        |  yes     |  ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition.                          |
| ParentToConstraint    |  no      |  Transformation from parent base coordinate system to constraint base coordinate system (cs_C). This coordinate system (cs_C) represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed. |
| TranslationConstraint |  no      |  TranslationConstraint with cs_C as base.           |
| RotationConstraint    |  no      |  RotationConstraint with cs_C as base.              |
| WeightingFactor       |  no      |  Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. |


Examples for constraint values:
```javascript
new geo_constr_1 = MGeometryConstraint("<ObjID>")
new geo_constr_2 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1)
new geo_constr_3 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, TranslationConstraint=trl_constr_1)
new geo_constr_4 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, RotationConstraint=interval3_2, WeightingFactor=0.9)
```
## Velocity Constraint
## Velocity Constraint

Constraining the velocity of an object.

| MVelocityConstraint |
| ------ |
| +ParentObjectID: string <br /> +ParentToConstraint: MTransform <br /> +TranslationalVelocity: MVector3 <br /> +RotationalVelocity: MVector3 <br /> +WeightingFactor: double |

<ins> Detailed description of available parameters: 

| Parameter Name        | Required | Description                                         |
|-----------------------|----------|-----------------------------------------------------|
| ParentObjectID        |  yes     |  ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition.                          |
| ParentToConstraint    |  no      |  Transformation from parent base coordinate system to constraint base coordinate system (cs_C). This coordinate system (cs_C) represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed. |
| TranslationVelocity   |  no      |  Vector for translation constraint with cs_C as base. Unit = [m/s]           |
| RotationVelocity      |  no      |  Vector for rotation constraint with cs_C as base. Unit = [rad/s]              |
| WeightingFactor       |  no      |  Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. |

Examples for constraint values:
```javascript
new v_constr_1 = MVelocityConstraint("<ObjID>")
new v_constr_2 = MVelocityConstraint("<ObjID>", ParentToConstraint=trafo_1)
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0))
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0), RotationalVelocity = new MVector3(0.0, 0.0, 0.0))

```

## Acceleration Constraint

Constraining the acceleration of an object.

| MAccelerationConstraint |
| ------ |
| +ParentObjectID: string <br /> +ParentToConstraint: MTransform <br /> +TranslationalAcceleration: MVector3 <br /> +RotationalAcceleration: MVector3 <br /> +WeightingFactor: double |

<ins> Detailed description of available parameters: 

| Parameter Name        | Required | Description                                         |
|-----------------------|----------|-----------------------------------------------------|
| ParentObjectID        |  yes     |  ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition.                          |
| ParentToConstraint    |  no      |  Transformation from parent base coordinate system to constraint base coordinate system (cs_C). This coordinate system (cs_C) represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed. |
| TranslationalAcceleration |  no      |  Vector for translation constraint with cs_C as base. Unit = [m/s^2]           |
| RotationalAcceleration  |  no      |  Vector for rotation constraint with cs_C as base. Unit = [rad/s^2]    |
| WeightingFactor       |  no      |  Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. |

Examples for constraint values:
```javascript
new acc_constraint_1 = MAccelerationConstraint("<ObjID>", TranslationalAcceleration=new MVector3(0.1, 1.0, 0.0)))
```

## PathConstraint 
Describes a path to follow, consisting of polygon points.

| MPathConstraint |
| ------ |
| +PolygonPoints: list<MGeometryConstraint> <br /> +WeightingFactor: double |

<ins> Detailed description of available parameters: 

| Parameter Name        | Required | Description                                         |
|-----------------------|----------|-----------------------------------------------------|
| PolygonPoints         |  yes     |  A predefined path, consisting out of [MGeometryConstraints](06-MGeometryConstraint) contained in a list format.               |
| WeightingFactor       |  no      |  Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. |

Examples for constraint values:
```javascript
new path_constraint_1 = MPathConstraint(new List(geo_constr_1, geo_constr_2, geo_constr_3))
```

## JointPathConstraint
Defines a path for specific joint of an avatar.


| MJointPathConstraint |
| ------ |
| +JointType: MJointType <br /> +PathConstraint: MPathConstraint |

<ins> Detailed description of available parameters: 

| Parameter Name         | Required | Description                                         |
|------------------------|----------|-----------------------------------------------------|
| JointType              |  yes     |  Type of the designated joint of the avatar         |
| PathConstraint         |  yes     |  Defined path for the corresponding joint.          |

Examples for constraint values:
```javascript
new joint_path_constraint_1 = MJointPathConstraint(MJointType.RightWrist, path_constraint_1)
```

## Joint Constraint
Defines a joint of an avatar, which then will be affected by different constraint types.

| MJointConstraint |
| ------ |
| +JointType: MJointType <br /> +GeometryConstraint: MGeometryConstraint <br /> +VelocityConstraint: MVelocityConstraint <br /> +AccelerationConstraint: MAccelerationConstraint |

<ins> Detailed description of available parameters: 

| Parameter Name         | Required | Description                                         |
|------------------------|----------|-----------------------------------------------------|
| JointType              |  yes     |  Type of the designated joint of the avatar         |
| GeometryConstraint     |  no      |  |
| VelocityConstraint     |  no      |  |
| AccelerationConstraint |  no      |  |

Examples for constraint values:
```javascript
new joint_constraint_1 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2)
new joint_constraint_2 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2, VelocityConstraint=v_constr_1)

```


## Posture Constraint
Describes a predefined avatar posture. The posture can be defined in two ways. First, a (partial) posture as MAvatarPostureValues can be provided. Second, joint constraints can be provided for individual joints. The second option is ideal if global joint positions are supposed to be defined. It is possible, to provide empty AvatarPostureValues and constrain the posture purely with joint constraints. 

| MPostureConstraint |
| ------ |
| +posture: MAvatarPostureValues <br /> +JointConstraints: list<MJointConstraint> |

<ins> Detailed description of available parameters: 

| Parameter Name         | Required | Description                                         |
|------------------------|----------|-----------------------------------------------------|
| Posture                |  yes     |  Specific posture of an avatar.                     |
| JointConstraints       |  no      |  Required avatar joints for creating the posture.   |



## Constraint Examples

```javascript

new interval_1 = MInterval(0.0, 0.0)
new interval_2 = MInterval(0.0, Infinity)
new interval_3 = MInterval(-Infinity, -4.0)

new interval3_1 = MInterval3(interval_1, interval_2, interval_3)
new interval3_2 = MInterval3(interval_1, interval_1, interval_1)

new trl_constr_1 = new MTranslationConstraint(MTranslationConstraintType.BOX, interval3_1)

new trafo_1 = MTransform("<ObjID>")

new geo_constr_1 = MGeometryConstraint("<ObjID>")
new geo_constr_2 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1)
new geo_constr_3 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, TranslationConstraint=trl_constr_1)
new geo_constr_4 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, RotationConstraint=interval3_2, WeightingFactor=0.9)

new v_constr_1 = MVelocityConstraint("<ObjID>")
new v_constr_2 = MVelocityConstraint("<ObjID>", ParentToConstraint=trafo_1)
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0))
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0), RotationalVelocity = new MVector3(0.0, 0.0, 0.0))

new path_constraint_1 = MPathConstraint(new List(geo_constr_1, geo_constr_2, geo_constr_3))

new joint_constraint_1 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2)
new joint_constraint_2 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2, VelocityConstraint=v_constr_1)

new joint_path_constraint_1 = MJointPathConstraint(MJointType.RightWrist, path_constraint_1)

new acc_constraint_1 = MAccelerationConstraint("<ObjID>", TranslationalAcceleration=new MVector3(0.1, 1.0, 0.0)))

new joint_list_1 = [MJointType.RightWrist, MJointType.LeftWrist]

```


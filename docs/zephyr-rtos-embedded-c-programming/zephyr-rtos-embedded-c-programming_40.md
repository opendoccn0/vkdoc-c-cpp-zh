# enum 指定了该 int 属性可能采用的已知值
resolution:
type: int
required: false
enum:

Array-with-default:
type: array
required: false
default: [1, 2, 3] # 等同于 'array-with-default = '
String-with-default:
type: string
required: false
default: "foo"
String-array-with-default:
type: string-array
required: false
default: ["foo", "bar"] # 等同于

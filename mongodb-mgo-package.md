## Go언어에 MongoDB 연결

### gopkg.in/mgo.v2
> https://labix.org/mgo

gopkg.in/mgo.v2 패키지를 사용하여 MongoDB연결
```
go get gopkg.in/mgo.v2
```

### Model struct 사용시 주의사항
model struct작성시 컬럼명을  MongoDB와 같은 컬럼명으로 익명처리(?)해주어야 제대로 출력된다.
```go
type MstArea struct {
    ID     int    `json:"id" bson:"_id"`
    AreaID int    `json:"areaId" bson:"areaId"`
    Name   string `json:"name" bson:"name"`
}
```

### Select query
```go
//connection
mongoPath := "mongodb://localhost"
s, err := mgo.Dial(mongoPath)
conn := s.DB("CHRODB2_KOR").C("mst_area")

// one
results := MstArea{}
oid := bson.ObjectIdHex("5774903a807d572c6ea8632b")
err := conn.FindId(oid).One(&results)

// all
var results []MstArea
err := conn.Find(nil).All(&results)
```

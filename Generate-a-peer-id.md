Code:
```go
import (
	"log"

	tc "github.com/JustSlowww/yatc/v1"
)

func main() {
// Remember To Create your client which in this instance is called c
id, err := c.GeneratePeerId()
	if err != nil {
		log.Println("GenPeerID error: " + err.Error())
		return
	}
}
```
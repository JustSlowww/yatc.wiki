Code: 
```go
import (
	"fmt"
	"log"
	tc "github.com/JustSlowww/yatc/v1"
)

func main() {
	c, err := tc.NewClient(tc.Config{
		DownloadDirectory: "C:/Users/SlowOnARocket/Downloads/",
		MaxPeers:          512,
		ListenPort:        10000,
	})
    // These Params Can All Be Customized !
	if err != nil {
		log.Println("Failed to create a new client: " + err.Error()) // you can also use fmt.Printline or slog whatever you want!
		return
	}
}
```
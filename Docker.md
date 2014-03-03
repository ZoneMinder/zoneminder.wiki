## Examples

# First...
```bash
sudo docker build -t='kylejohnson/release-1.27' github.com/ZoneMinder/ZoneMinder
CID=$(sudo docker run -P -d -t kylejohnson/release-1.27)
sudo docker port $CID 22
sudo docker port $CID 80
```
You can now access zoneminder on the ports listed in the last two commands.
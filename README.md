```sh
npx http-server -p 8000 -a 127.0.0.1 -c3600 --silent 
```

```sh
export PAGER=cat
V=$(sdk list java | grep -oE '\b8\.0\.[0-9.+]+-tem' | head -n 1)
echo "Se cai: $V"
if [ -n "$V" ]; then
  sdk install java "$V"
  sdk default java "$V"
  sdk use java "$V"
  hash -r
  java -version
else
  sdk list java | grep -E ' 8\.'
fi
```

```sh
java -jar forge-1.12.2-14.23.5.2864-installer.jar --installServer
```

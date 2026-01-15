# 域名检查服务 fastdomaincheck

一个基于Python和MCP协议的域名注册状态检查服务器，支持批量检查和双重验证。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| check_domains |  Check if multiple domain names are registered.  Usage:     Input: A list of domain names to check (e.g. ["example.com", "test.com"])     Output: JSON object containing registration status of each domain:     {       "results": {         "example.com": {           "registered": true         },         "test.com": {           "registered": false         }       }     }  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419077803011](https://mcp.xiaobenyang.com/inspector/1777419077803011)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419077803011](https://mcp.xiaobenyang.com/inspector/1777419077803011)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "域名检查服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419077803011/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "域名检查服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419077803011/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "域名检查服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419077803011",
          },
          "transport": "stdio"
        }
      }
}

```

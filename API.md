> Intentionally skipping checks but it will be implemented too

```c

Router *api_router = create_router("/api");
SET_CONTEXT(api_router);

REGISTER_HTTP_POST(router, "/blog/create", create_blog); // -> /api/blog/create POST with body
REGISTER_HTTP_GET(router, "/blog", get_blogs);   // -> /api/blogs GET results in json
REGISTER_HTTP_GET(router, "/blog/:id", get_blog_with_id);
```


```c
int
create_blog(Router* r, void* context, Body* body)
{
    // .. do some operation
    send_json(r, parse_json(...));
    return;
}

int
get_blogs(Router* r, void* context, Options* options)
{
    // get from db
    DBConn *db = (DBConn*)context;
    Result result* = get_blog_from_db(db);
    JsonResult json_data = parse_json(result.data);
    send_json(result.data);
}

int
get_blogs(Router* r, void* context, Options* options)
{
    // get from db
    DBConn *db = (DBConn*)context;
    Params *params = parse_data(options.params);
    Result result* = get_blog_from_db_by_id(db, params.id);
    JsonResult json_data = parse_json(result.data);
    send_json(result.data);
}
```

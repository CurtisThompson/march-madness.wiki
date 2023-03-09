Dash is a popular low-code framework for building machine learning and data web apps. Dash uses the front-end UI framework of React.js and the data graphing library Plotly.js to create web apps within minutes. A Dash app is also built on top of Flask, which allows you to deploy the web app on a virtual machine or as a Docker image.

# Creating An App In Dash

The following code can be used as a template for a Dash app.

```python
from dash import Dash, dcc, html, Input, Output

app = Dash(__name__)

app.layout = html.Div([
    dcc.Dropdown(['London', 'Birmingham', 'Leicester'], 'Birmingham', id='example-dropdown'),
    dcc.Graph(id='example-graph')
])

@app.callback(
    Output('example-graph', 'children'),
    Input('example-dropdown', 'value')
)
def update_output(value):
    return get_graph_data(value)

if __name__ == '__main__':
    app.run_server(debug=True)
```

Firstly you must define an app by instantiating `Dash()`.

Then you can specify the layout of the app by modifying the `app.layout` parameter. Dash has built-in HTML objects that can be accessed within `dash.html`, and built-in data objects that can be accessed through `dash.dcc`.

To create an interactive app, you must define callback functions. These take inputs from the web page, and output back to other web page objects. They are called whenver one of the inputs changes in value.

Several examples of simple Dash apps exist on the [Dash GitHub page](https://github.com/plotly/dash). For more features of Dash, see the [documentation](https://dash.plotly.com/introduction).
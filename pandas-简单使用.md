### pandas 的数据结构

*pandas包含两种最主要数据结构：序列（Series）和数据框（DataFrame）。
对于这两个数据结构，有两个最基本的概念：轴（Axis）和标签（Label），对于二维数据结构，轴是指行和列，轴标签是指行的索引和列的名称，存储轴标签的数据结构是Index结构。<br>*
*https://www.gairuo.com/p/pandas-data-structure*

```python
import pandas as pd
```

#### Series

```python
ser1 = pd.Series([1, 2, 3, 4])
ser1
```

    0    1
    1    2
    2    3
    3    4
    dtype: int64

#### DataFrame

*数据框（DataFrame）存储的是二维数据，数据框的结构由row和column构成，每一行都有一个row label，每一列都有一个column label，把row和column称作axis，把row label和column label称作axis label。通常情况下，column label 是文本类型，是列名称（column name），而row label是数值类型，也称作行索引（row index）。*

```python
df1 = pd.DataFrame([{"name":"Annie", "age":7, "sex": "female"}, 
                    {"name":"Lee Sin", "age":36, "sex": "male"}, 
                    {"name":"Leona", "age":27, "sex": "female"}, 
                    {"name":"Timo", "age": 15, "sex": "male"}
                   ])
df1
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

### pandas 的数据类型

字符串类型：object.
整数类型：Int64，Int32，Int16, Int8.
无符号整数：UInt64，UInt32，UInt16, UInt8.
浮点数类型：float64，float32.
int64

#### 查看Series的数据类型

```python
ser1.dtypes
```

    dtype('int64')

#### 查看DataFrame的数据类型

```python
df1.dtypes
```

    name    object
    age      int64
    sex     object
    dtype: object

#### 查看DataFrame中某个字段的类型

```python
df1.name.dtypes
```

    dtype('O')

#### 修改数据类型

```python
df1 = df1.astype({'age': 'float'})
df1.age.dtypes
```

    dtype('float64')

### 生成数据对象，以DataFame为例

#### python 数据生成DataFrame

```python
py_list = [["Annie", 7, "female"],
           ["Lee Sin", 36, "male"],
           ["Leona", 27, "female"],
           ["Timo", 15, "male"]]
df_list = pd.DataFrame(py_list, columns=['name', 'age', 'sex'])
df_list
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

```python
py_dict = {"name":["Annie", "Lee Sin", "Leona", "Timo"],
           "age":[7, 36, 27, 15],
           "sex":["female", "male", "female", "male"]}
df_dict = pd.DataFrame(py_dict)
df_dict
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_dict1 = pd.DataFrame.from_dict(py_dict)
df_dict1
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

```python
py_record = [{"name":"Annie", "age":7, "sex": "female"}, 
             {"name":"Lee Sin", "age":36, "sex": "male"}, 
             {"name":"Leona", "age":27, "sex": "female"}, 
             {"name":"Timo", "age": 15, "sex": "male"}
            ]
df_record = pd.DataFrame(py_record)
df_record
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_record1 = pd.DataFrame.from_records(py_record)
df_record1
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

#### 从excel/csv/json等 中读入

```
pd.read_excel()
pd.read_csv()
...
```

#### 直接从数据库中读

```python
import pymysql
mysql_cn= pymysql.connections.Connection(host='localhost', port=3306,user='root', password='123456', database='demodb')
df = pd.read_sql('select * from user;', con=mysql_cn)
mysql_cn.close()
```

```python
df
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>id</th>
      <th>name</th>
      <th>age</th>
      <th>sex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>Annie</td>
      <td>7</td>
      <td>female</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>Lee Sin</td>
      <td>36</td>
      <td>male</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>Leona</td>
      <td>27</td>
      <td>female</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>Timo</td>
      <td>15</td>
      <td>male</td>
    </tr>
  </tbody>
</table>
</div>

### index的用途

*把数据存储于普通的column也能用于数据查询，那么使用index有什么好处？<br>
index的用途总结：<br>
1.更方便的数据查询<br>
2.使用index可以获得性能提升*<br>

```python
df_dmsc_raw = pd.read_csv('./DMSC.csv')
```

```python
df_dmsc_raw.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>1</td>
      <td>然潘</td>
      <td>2015-05-13</td>
      <td>3</td>
      <td>连奥创都知道整容要去韩国。</td>
      <td>2404</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>2</td>
      <td>更深的白色</td>
      <td>2015-04-24</td>
      <td>2</td>
      <td>非常失望，剧本完全敷衍了事，主线剧情没突破大家可以理解，可所有的人物都缺乏动机，正邪之间、...</td>
      <td>1231</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>3</td>
      <td>有意识的贱民</td>
      <td>2015-04-26</td>
      <td>2</td>
      <td>2015年度最失望作品。以为面面俱到，实则画蛇添足；以为主题深刻，实则老调重弹；以为推陈出...</td>
      <td>1052</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>4</td>
      <td>不老的李大爷耶</td>
      <td>2015-04-23</td>
      <td>4</td>
      <td>《铁人2》中勾引钢铁侠，《妇联1》中勾引鹰眼，《美队2》中勾引美国队长，在《妇联2》中终于...</td>
      <td>1045</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>5</td>
      <td>ZephyrO</td>
      <td>2015-04-22</td>
      <td>2</td>
      <td>虽然从头打到尾，但是真的很无聊啊。</td>
      <td>723</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_movie_id = df_dmsc_raw\
.filter(['Movie_Name_CN'])\
.drop_duplicates(['Movie_Name_CN'],keep='first')\
.reset_index(drop=True)
df_movie_id = df_movie_id.assign(movie_id=df_movie_id.index)
```

```python
df_movie_id.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Movie_Name_CN</th>
      <th>movie_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>复仇者联盟2</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>大鱼海棠</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>美国队长3</td>
      <td>2</td>
    </tr>
    <tr>
      <th>3</th>
      <td>十二生肖</td>
      <td>3</td>
    </tr>
    <tr>
      <th>4</th>
      <td>九层妖塔</td>
      <td>4</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_dmsc = df_dmsc_raw.merge(df_movie_id, on=['Movie_Name_CN'])
df_dmsc.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>1</td>
      <td>然潘</td>
      <td>2015-05-13</td>
      <td>3</td>
      <td>连奥创都知道整容要去韩国。</td>
      <td>2404</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>2</td>
      <td>更深的白色</td>
      <td>2015-04-24</td>
      <td>2</td>
      <td>非常失望，剧本完全敷衍了事，主线剧情没突破大家可以理解，可所有的人物都缺乏动机，正邪之间、...</td>
      <td>1231</td>
      <td>0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>3</td>
      <td>有意识的贱民</td>
      <td>2015-04-26</td>
      <td>2</td>
      <td>2015年度最失望作品。以为面面俱到，实则画蛇添足；以为主题深刻，实则老调重弹；以为推陈出...</td>
      <td>1052</td>
      <td>0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>4</td>
      <td>不老的李大爷耶</td>
      <td>2015-04-23</td>
      <td>4</td>
      <td>《铁人2》中勾引钢铁侠，《妇联1》中勾引鹰眼，《美队2》中勾引美国队长，在《妇联2》中终于...</td>
      <td>1045</td>
      <td>0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>5</td>
      <td>ZephyrO</td>
      <td>2015-04-22</td>
      <td>2</td>
      <td>虽然从头打到尾，但是真的很无聊啊。</td>
      <td>723</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_dmsc.count()
```

    ID               2125056
    Movie_Name_EN    2125056
    Movie_Name_CN    2125056
    Crawl_Date       2125056
    Number           2125056
    Username         2124907
    Date             2125056
    Star             2125056
    Comment          2125056
    Like             2125056
    movie_id         2125056
    dtype: int64

```python
df_dmsc_index = df_dmsc.set_index("movie_id", drop=False)
df_dmsc_index.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>1</td>
      <td>然潘</td>
      <td>2015-05-13</td>
      <td>3</td>
      <td>连奥创都知道整容要去韩国。</td>
      <td>2404</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>2</td>
      <td>更深的白色</td>
      <td>2015-04-24</td>
      <td>2</td>
      <td>非常失望，剧本完全敷衍了事，主线剧情没突破大家可以理解，可所有的人物都缺乏动机，正邪之间、...</td>
      <td>1231</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>2</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>3</td>
      <td>有意识的贱民</td>
      <td>2015-04-26</td>
      <td>2</td>
      <td>2015年度最失望作品。以为面面俱到，实则画蛇添足；以为主题深刻，实则老调重弹；以为推陈出...</td>
      <td>1052</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>3</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>4</td>
      <td>不老的李大爷耶</td>
      <td>2015-04-23</td>
      <td>4</td>
      <td>《铁人2》中勾引钢铁侠，《妇联1》中勾引鹰眼，《美队2》中勾引美国队长，在《妇联2》中终于...</td>
      <td>1045</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>4</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>5</td>
      <td>ZephyrO</td>
      <td>2015-04-22</td>
      <td>2</td>
      <td>虽然从头打到尾，但是真的很无聊啊。</td>
      <td>723</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_dmsc_index.index
```

    Int64Index([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
                ...
                27, 27, 27, 27, 27, 27, 27, 27, 27, 27],
               dtype='int64', name='movie_id', length=2125056)

#### 根据查询数据

```python
df_dmsc_index.loc[5].head()
df_dmsc_index.loc[5].tail()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5</th>
      <td>292854</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>1</td>
      <td>凌晓疯</td>
      <td>2015-07-12</td>
      <td>4</td>
      <td>有人说挺《小时代》的人都将在电影史耻辱柱上有一席之地。那么给《大圣归来》的打一星的人也是如...</td>
      <td>12359</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292855</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>2</td>
      <td>taoxinxu释凡</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>京剧+摇滚+大话西游配乐，孙猴如何解印、老师傅咋来悬空寺是败笔，但有气魄、胆识、干劲、瑕不...</td>
      <td>5853</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292856</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>3</td>
      <td>三体重症患者</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>四星。1.甩开《超能陆战队》这种屎片几百条大街。2.西游记新编，无论从故事创作还是动画特效...</td>
      <td>5483</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292857</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>4</td>
      <td>hogdeer</td>
      <td>2015-07-01</td>
      <td>1</td>
      <td>实在不喜欢这种病毒式宣传方式，上映前一堆人在各大网站洗脑，电影怎么怎么好，哭成狗，官方没钱...</td>
      <td>4185</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292858</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>5</td>
      <td>影志</td>
      <td>2015-07-03</td>
      <td>2</td>
      <td>造型太杂（结尾大蠕虫甚至恶心和吓人），角色形象cos痕迹明显（《超能陆战队》反派、《大话西...</td>
      <td>3526</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>

```python
df_dmsc_index.iloc[4]
```

    ID                                    4
    Movie_Name_EN    Avengers Age of Ultron
    Movie_Name_CN                    复仇者联盟2
    Crawl_Date                   2017-01-22
    Number                                5
    Username                        ZephyrO
    Date                         2015-04-22
    Star                                  2
    Comment               虽然从头打到尾，但是真的很无聊啊。
    Like                                723
    movie_id                              0
    Name: 0, dtype: object

#### 使用index可以获得性能提升

*1.如果index是唯一的,Pandas会使用哈希表优化，查询性能为O(1)<br>*
*2.如果index不是唯一的，但是有序，Pandas会使用二分查找算法，查询性能为O(logN)<br>*
*3.如果index是完全随机的，那么每次查询都要扫描全表，查询性能为O(N)*

```python
%%time
# 根据index查询
df_dmsc_index.loc[5].head()
```

    CPU times: user 384 µs, sys: 26 µs, total: 410 µs
    Wall time: 401 µs

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5</th>
      <td>292854</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>1</td>
      <td>凌晓疯</td>
      <td>2015-07-12</td>
      <td>4</td>
      <td>有人说挺《小时代》的人都将在电影史耻辱柱上有一席之地。那么给《大圣归来》的打一星的人也是如...</td>
      <td>12359</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292855</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>2</td>
      <td>taoxinxu释凡</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>京剧+摇滚+大话西游配乐，孙猴如何解印、老师傅咋来悬空寺是败笔，但有气魄、胆识、干劲、瑕不...</td>
      <td>5853</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292856</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>3</td>
      <td>三体重症患者</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>四星。1.甩开《超能陆战队》这种屎片几百条大街。2.西游记新编，无论从故事创作还是动画特效...</td>
      <td>5483</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292857</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>4</td>
      <td>hogdeer</td>
      <td>2015-07-01</td>
      <td>1</td>
      <td>实在不喜欢这种病毒式宣传方式，上映前一堆人在各大网站洗脑，电影怎么怎么好，哭成狗，官方没钱...</td>
      <td>4185</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292858</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>5</td>
      <td>影志</td>
      <td>2015-07-03</td>
      <td>2</td>
      <td>造型太杂（结尾大蠕虫甚至恶心和吓人），角色形象cos痕迹明显（《超能陆战队》反派、《大话西...</td>
      <td>3526</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>

```python
%%time
# 根据columns查询
df_dmsc_index[df_dmsc_index['movie_id']==5].head()
```

    CPU times: user 24.3 ms, sys: 4.58 ms, total: 28.9 ms
    Wall time: 31.9 ms

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5</th>
      <td>292854</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>1</td>
      <td>凌晓疯</td>
      <td>2015-07-12</td>
      <td>4</td>
      <td>有人说挺《小时代》的人都将在电影史耻辱柱上有一席之地。那么给《大圣归来》的打一星的人也是如...</td>
      <td>12359</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292855</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>2</td>
      <td>taoxinxu释凡</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>京剧+摇滚+大话西游配乐，孙猴如何解印、老师傅咋来悬空寺是败笔，但有气魄、胆识、干劲、瑕不...</td>
      <td>5853</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292856</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>3</td>
      <td>三体重症患者</td>
      <td>2015-07-05</td>
      <td>4</td>
      <td>四星。1.甩开《超能陆战队》这种屎片几百条大街。2.西游记新编，无论从故事创作还是动画特效...</td>
      <td>5483</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292857</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>4</td>
      <td>hogdeer</td>
      <td>2015-07-01</td>
      <td>1</td>
      <td>实在不喜欢这种病毒式宣传方式，上映前一堆人在各大网站洗脑，电影怎么怎么好，哭成狗，官方没钱...</td>
      <td>4185</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>292858</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>5</td>
      <td>影志</td>
      <td>2015-07-03</td>
      <td>2</td>
      <td>造型太杂（结尾大蠕虫甚至恶心和吓人），角色形象cos痕迹明显（《超能陆战队》反派、《大话西...</td>
      <td>3526</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>

##### 测试一：完全随机的顺序查询

```python
# 将数据随机打散
from sklearn.utils import shuffle
df_shuffle = shuffle(df_dmsc_index)
df_shuffle.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>18</th>
      <td>1288438</td>
      <td>The Ghouls</td>
      <td>寻龙诀</td>
      <td>2017-01-25</td>
      <td>16775</td>
      <td>赵扑倒</td>
      <td>2015-12-20</td>
      <td>4</td>
      <td>陈坤真他妈帅 真他妈帅气逼人 真他妈帅气逼死人 赞美三主演</td>
      <td>0</td>
      <td>18</td>
    </tr>
    <tr>
      <th>13</th>
      <td>968051</td>
      <td>My Sunshine</td>
      <td>何以笙箫默</td>
      <td>2017-01-30</td>
      <td>26263</td>
      <td>Rievcer</td>
      <td>2015-05-01</td>
      <td>2</td>
      <td>基本无亮点 可能是我电视剧先入为主的缘故 感觉电影版内容太跳跃 人物太空洞 但本来就是抱着...</td>
      <td>0</td>
      <td>13</td>
    </tr>
    <tr>
      <th>16</th>
      <td>1144707</td>
      <td>The Avengers</td>
      <td>复仇者联盟</td>
      <td>2017-01-22</td>
      <td>75641</td>
      <td>Ryan</td>
      <td>2013-03-07</td>
      <td>4</td>
      <td>Marvel！Marvel！！Marvel！！！无条件喜欢~</td>
      <td>0</td>
      <td>16</td>
    </tr>
    <tr>
      <th>16</th>
      <td>1119355</td>
      <td>The Avengers</td>
      <td>复仇者联盟</td>
      <td>2017-01-22</td>
      <td>48662</td>
      <td>大屁股平躺腰疼</td>
      <td>2015-05-13</td>
      <td>4</td>
      <td>最后一个彩蛋太搞了</td>
      <td>0</td>
      <td>16</td>
    </tr>
    <tr>
      <th>12</th>
      <td>908354</td>
      <td>Lost In Thailand</td>
      <td>泰囧</td>
      <td>2017-01-06</td>
      <td>52291</td>
      <td>Novocain</td>
      <td>2013-01-02</td>
      <td>4</td>
      <td>觉得没《人再囧途》，也缺少了那种感动。</td>
      <td>0</td>
      <td>12</td>
    </tr>
  </tbody>
</table>
</div>

```python
# 索引是否递增
df_shuffle.index.is_monotonic_increasing
```

    False

```python
# 索引是否唯一
df_shuffle.index.is_unique
```

    False

```python
%%time 
df_shuffle.loc[5].head()
```

    CPU times: user 47.9 ms, sys: 7.38 ms, total: 55.3 ms
    Wall time: 111 ms

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5</th>
      <td>377449</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>86133</td>
      <td>淡了</td>
      <td>2016-10-01</td>
      <td>5</td>
      <td>好</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>335084</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>43056</td>
      <td>头号精神病</td>
      <td>2015-10-02</td>
      <td>5</td>
      <td>不可避免有些抄袭的影子，或者应该称之为借鉴吧。但是确实看到了很大的希望。</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>294744</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>1926</td>
      <td>十月</td>
      <td>2015-07-30</td>
      <td>3</td>
      <td>支持国产动画越来越好。</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>409124</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>119064</td>
      <td>一念成佛</td>
      <td>2015-07-14</td>
      <td>5</td>
      <td>翻贴吧发现有些人喷大圣里的boss抄袭《千与千寻》里的无脸男，简直不能忍！！现在的人连自己...</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>402517</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>112277</td>
      <td>no-one</td>
      <td>2015-07-18</td>
      <td>5</td>
      <td>大圣归来太赞了！每一帧的风景都美哭，本来很担心照搬西游记的剧情结果非常惊喜，配乐有中国特色...</td>
      <td>0</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>

##### 测试二：将index排序后查询

```python
df_sort = df_shuffle.sort_index()
df_sort.head()
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>19778</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>20677</td>
      <td>泼猴</td>
      <td>2015-05-13</td>
      <td>4</td>
      <td>眼里只有寡姐！</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>32780</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>34251</td>
      <td>stellazhangcr7</td>
      <td>2015-05-26</td>
      <td>3</td>
      <td>可能因为没看过漫威的系列漫画，对几位超级英雄的影片也不是很了解，感觉这部电影就是眼花缭乱的...</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>1206</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>1414</td>
      <td>小花明日香</td>
      <td>2015-04-30</td>
      <td>4</td>
      <td>我在眼拙没认出来克里斯埃文斯就是当年神奇四侠里面的火人的情况下再度迷上了他，这好像那个两度...</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>42983</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>44967</td>
      <td>不会物理</td>
      <td>2016-03-07</td>
      <td>4</td>
      <td>观众朋友们，我们想死你啦。看完别走，之后几部电影的票钱先交一下。</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>0</th>
      <td>30687</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>32086</td>
      <td>说唱俑</td>
      <td>2015-05-16</td>
      <td>3</td>
      <td>影院版的字幕翻译太low，笑点都没译出来，奥创太弱，显得复联也很弱，后面创造出的那个玩意是...</td>
      <td>0</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>

```python
# 索引是否递增
df_sort.index.is_monotonic_increasing
```

    True

```python
# 索引是否唯一
df_sort.index.is_unique
```

    False

```python
%%time 
df_sort.loc[5].head()
```

    CPU times: user 419 µs, sys: 26 µs, total: 445 µs
    Wall time: 435 µs

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
    <tr>
      <th>movie_id</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>5</th>
      <td>345768</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>53897</td>
      <td>空爪</td>
      <td>2015-07-20</td>
      <td>3</td>
      <td>想了想还是三星吧，效果在国漫里算良心，但不能忽视自己在影院差点睡着的事实</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>415455</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>125485</td>
      <td>mikolovetony</td>
      <td>2015-07-13</td>
      <td>5</td>
      <td>自来水怎么了？给好片子打满分怎么了？你们这都没看过的一星喜欢什么？“青春”撕逼小时代123...</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>303786</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>11223</td>
      <td>AlmostHuman</td>
      <td>2015-07-15</td>
      <td>4</td>
      <td>槽点满满但是每当小刀会序曲响起的时候整个人就废了！！！大圣真心帅我一脸！快22了居然在电影...</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>416993</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>127039</td>
      <td>Confidence</td>
      <td>2015-07-12</td>
      <td>5</td>
      <td>非常棒的一部电影，对西游记里的人物关系进行了一些改编，但是你又不会觉得很离谱。更重要的是他...</td>
      <td>0</td>
      <td>5</td>
    </tr>
    <tr>
      <th>5</th>
      <td>371043</td>
      <td>CUG King of Heroes</td>
      <td>大圣归来</td>
      <td>2017-01-03</td>
      <td>79621</td>
      <td>爱鲸鱼的十三郎</td>
      <td>2016-07-11</td>
      <td>5</td>
      <td>时隔一年把影评补上，爱了大圣这么久，感到依旧在。大圣归来很棒！诚意之做</td>
      <td>1</td>
      <td>5</td>
    </tr>
  </tbody>
</table>
</div>

#### 自动的数据对齐功能

```python
df1 = pd.DataFrame([1, 2,3], index=['a', 'b', 'c'], columns=['A'])
df1
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>a</th>
      <td>1</td>
    </tr>
    <tr>
      <th>b</th>
      <td>2</td>
    </tr>
    <tr>
      <th>c</th>
      <td>3</td>
    </tr>
  </tbody>
</table>
</div>

```python
df2 = pd.DataFrame([4,5,6], index=['b', 'c', 'd'],columns=['A'])
df2
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>b</th>
      <td>4</td>
    </tr>
    <tr>
      <th>c</th>
      <td>5</td>
    </tr>
    <tr>
      <th>d</th>
      <td>6</td>
    </tr>
  </tbody>
</table>
</div>

```python
df1 + df2
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>A</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>a</th>
      <td>NaN</td>
    </tr>
    <tr>
      <th>b</th>
      <td>6.0</td>
    </tr>
    <tr>
      <th>c</th>
      <td>8.0</td>
    </tr>
    <tr>
      <th>d</th>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div>

```python
df.fillna(0)
```

### 数据重塑-合并(merge)

*pandas的merge，相当于sql的join，将不同的表按key关联到一个表*

#### merge语法

```
pd.merge(left, right, how='inner', on=None, left_on=None, right_on=None,
         left_index=False, right_index=False, sort=True,
         suffixes=('_x', '_y'), copy=True, indicator=False,
         validate=None)```<br>
*how：连接方式，默认为inner，可设为inner/outer/left/righ,对应sql里的inner join/outer join/left join/ right join<br>*
*on：根据某个字段进行连接，必须存在于两个DateFrame中（若未同时存在，则需要分别使用left_on 和 right_on 来设置）<br>*
*left_on：左连接，以DataFrame1中用作连接键的列<br>*
*right_on：右连接，以DataFrame2中用作连接键的列<br>*
*left_index：bool, default False，将DataFrame1行索引用作连接键<br>*
*right_index：bool, default False，将DataFrame2行索引用作连接键<br>*
*sort：根据连接键对合并后的数据进行排列，默认为True<br>*
*suffixes：对两个数据集中出现的重复列，新数据集中加上后缀 _x, _y 进行区别<br>*

*https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html*

#### 以inner为例

##### pandas 实现


```python
%%time
df_result = pd.merge(df_dmsc_raw, df_movie_id, on=['Movie_Name_CN'], how='inner')
df_result.head()
```

    CPU times: user 1.12 s, sys: 195 ms, total: 1.32 s
    Wall time: 1.37 s

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
    
    .dataframe thead th {
        text-align: right;
    }

</style>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>Movie_Name_EN</th>
      <th>Movie_Name_CN</th>
      <th>Crawl_Date</th>
      <th>Number</th>
      <th>Username</th>
      <th>Date</th>
      <th>Star</th>
      <th>Comment</th>
      <th>Like</th>
      <th>movie_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>1</td>
      <td>然潘</td>
      <td>2015-05-13</td>
      <td>3</td>
      <td>连奥创都知道整容要去韩国。</td>
      <td>2404</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>2</td>
      <td>更深的白色</td>
      <td>2015-04-24</td>
      <td>2</td>
      <td>非常失望，剧本完全敷衍了事，主线剧情没突破大家可以理解，可所有的人物都缺乏动机，正邪之间、...</td>
      <td>1231</td>
      <td>0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>3</td>
      <td>有意识的贱民</td>
      <td>2015-04-26</td>
      <td>2</td>
      <td>2015年度最失望作品。以为面面俱到，实则画蛇添足；以为主题深刻，实则老调重弹；以为推陈出...</td>
      <td>1052</td>
      <td>0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>4</td>
      <td>不老的李大爷耶</td>
      <td>2015-04-23</td>
      <td>4</td>
      <td>《铁人2》中勾引钢铁侠，《妇联1》中勾引鹰眼，《美队2》中勾引美国队长，在《妇联2》中终于...</td>
      <td>1045</td>
      <td>0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4</td>
      <td>Avengers Age of Ultron</td>
      <td>复仇者联盟2</td>
      <td>2017-01-22</td>
      <td>5</td>
      <td>ZephyrO</td>
      <td>2015-04-22</td>
      <td>2</td>
      <td>虽然从头打到尾，但是真的很无聊啊。</td>
      <td>723</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>

##### python 实现

```python
dmsc_raw_set = df_dmsc_raw.to_dict(orient="records")
movie_id_set = df_movie_id.to_dict(orient="records")
```

```python
def dict_merge(dmsc_raw_set, movie_id_set):
    result_list = []
    for movie_comment in dmsc_raw_set:
        for movie_id in movie_id_set:
            if movie_comment['Movie_Name_CN'] == movie_id['Movie_Name_CN']:
                movie_comment.update({'movie_id': movie_id['movie_id']})
                result_list.append(movie_comment)
    return result_list
```

```python
%%time
result_list = dict_merge(dmsc_raw_set, movie_id_set)
result_list[:5]
```

    CPU times: user 8.95 s, sys: 652 ms, total: 9.6 s
    Wall time: 9.84 s
    
    
    
    
    
    [{'ID': 0,
      'Movie_Name_EN': 'Avengers Age of Ultron',
      'Movie_Name_CN': '复仇者联盟2',
      'Crawl_Date': '2017-01-22',
      'Number': 1,
      'Username': '然潘',
      'Date': '2015-05-13',
      'Star': 3,
      'Comment': ' 连奥创都知道整容要去韩国。',
      'Like': 2404,
      'movie_id': 0},
     {'ID': 1,
      'Movie_Name_EN': 'Avengers Age of Ultron',
      'Movie_Name_CN': '复仇者联盟2',
      'Crawl_Date': '2017-01-22',
      'Number': 2,
      'Username': '更深的白色',
      'Date': '2015-04-24',
      'Star': 2,
      'Comment': ' 非常失望，剧本完全敷衍了事，主线剧情没突破大家可以理解，可所有的人物都缺乏动机，正邪之间、妇联内部都没什么火花。团结-分裂-团结的三段式虽然老套但其实也可以利用积攒下来的形象魅力搞出意思，但剧本写得非常肤浅、平面。场面上调度混乱呆板，满屏的铁甲审美疲劳。只有笑点算得上差强人意。',
      'Like': 1231,
      'movie_id': 0},
     {'ID': 2,
      'Movie_Name_EN': 'Avengers Age of Ultron',
      'Movie_Name_CN': '复仇者联盟2',
      'Crawl_Date': '2017-01-22',
      'Number': 3,
      'Username': '有意识的贱民',
      'Date': '2015-04-26',
      'Star': 2,
      'Comment': ' 2015年度最失望作品。以为面面俱到，实则画蛇添足；以为主题深刻，实则老调重弹；以为推陈出新，实则俗不可耐；以为场面很high，实则high劲不足。气！上一集的趣味全无，这集的笑点明显刻意到心虚。全片没有任何片段给我有紧张激动的时候，太弱了，跟奥创一样。',
      'Like': 1052,
      'movie_id': 0},
     {'ID': 3,
      'Movie_Name_EN': 'Avengers Age of Ultron',
      'Movie_Name_CN': '复仇者联盟2',
      'Crawl_Date': '2017-01-22',
      'Number': 4,
      'Username': '不老的李大爷耶',
      'Date': '2015-04-23',
      'Star': 4,
      'Comment': ' 《铁人2》中勾引钢铁侠，《妇联1》中勾引鹰眼，《美队2》中勾引美国队长，在《妇联2》中终于……跟绿巨人表白了，黑寡妇用实际行动告诉了我们什么叫忠贞不二；而且为了治疗不孕不育连作战武器都变成了两支验孕棒(坚决相信快银没有死，后面还得回来)',
      'Like': 1045,
      'movie_id': 0},
     {'ID': 4,
      'Movie_Name_EN': 'Avengers Age of Ultron',
      'Movie_Name_CN': '复仇者联盟2',
      'Crawl_Date': '2017-01-22',
      'Number': 5,
      'Username': 'ZephyrO',
      'Date': '2015-04-22',
      'Star': 2,
      'Comment': ' 虽然从头打到尾，但是真的很无聊啊。',
      'Like': 723,
      'movie_id': 0}]

```python
len(result_list)
```

    2125056

```python
df_result.shape
```

    (2125056, 11)

```python

```

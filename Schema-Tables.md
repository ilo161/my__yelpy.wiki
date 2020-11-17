<h1>Users</h1>
<table>
  <thead>
    <th><code>column name</code></th>
    <th><code>data type</code></th>
    <th><code>details</code></th>
  </thead>
  <tbody> 
    <tr>
      <td> id</td>
      <td> integer</td>
      <td> not null, primary key</td>
    </tr>
    <tr>
      <td>username</td>
      <td>string</td>
      <td> not null, index, unique</td>
    </tr>
    <tr>
      <td>first_name</td>
      <td>string</td>
      <td> not null</td>
    </tr>
    <tr>
      <td>last_name</td>
      <td>string</td>
      <td> not null</td>
    </tr>
    <tr>
      <td>email</td> 
      <td>string</td>
      <td>not null, index, unique</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null, index, unique</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td> not null </td>
    </tr>
    <tr>
      <td>zip_code</td>
      <td>integer</td>
      <td> not null </td>
    </tr>
</table>
<br>
<br>
<h4>* index on username, unique:true</h4>
<h4>* index on email, unique:true</h4>
<h4>* index on session_token, unique:true</h4>

<h1>Business</h1>
<table>
  <thead>
    <th><code>column name</code></th>
    <th><code>data type</code></th>
    <th><code>details</code></th>
  </thead>
  <tbody> 
    <tr>
      <td> id</td>
      <td> integer</td>
      <td> not null, primary key</td>
    </tr>
    <tr>
      <td>business_name</td>
      <td>string</td>
      <td> not null, index</td>
    </tr>
    <tr>
      <td>address</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>city</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>state</td> 
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>zip_code</td>
      <td>integer</td>
      <td> not null </td>
    </tr>
    <tr>
      <td>website</td>
      <td>string</td>
      <td>uniqueness: true, default:""</td>
    </tr>
    <tr>
      <td>first_class</td>
      <td>boolean</td>
      <td>default:false</td>
    </tr>
    <tr>
      <td>category</td>
      <td>integer</td>
      <td>not null: true </td>
    </tr>
    <tr>
      <td>open_time</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>close_time</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>open_time_sat</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>open_time_sun</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>close_time_sat</td>
      <td>integer</td>
    </tr>
    <tr>
      <td>close_time_sun</td>
      <td>integer</td>
    </tr>
</table>
<h4>* index on business_name</h4>



<h1>Reviews</h1>
<table>
  <thead>
    <th><code>column name</code></th>
    <th><code>data type</code></th>
    <th><code>details</code></th>
  </thead>
  <tbody> 
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>business_id</td> 
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>author_id</td> 
      <td>integer</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td> not null</td>
    </tr>
    <tr>
      <td>body</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>rating</td>
      <td>integer</td>
      <td>not null</td>
    </tr>
    
</table>
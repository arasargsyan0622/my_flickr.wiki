# Entity Relationship Diagram

![](https://user-images.githubusercontent.com/97647869/166047442-2f6a1317-ccb0-4291-8b97-04e4379acf53.png)


## users
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>username</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>hashedPassword</td>
<td>string.binary</td>
<td>not null, unique</td>
</tr>
<tr>
<td>email</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## Image
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>title</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>content</td>
<td>text</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>albumId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>title</td>
<td>string</td>
<td>not null</td>
</tr>
</tbody>
</table>

## Album
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>title</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## comments
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, foreign key</td>
</tr>
<tr>
<tr>
<td>imageId</td>
<td>integer</td>
<td>nullable, foreign key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>
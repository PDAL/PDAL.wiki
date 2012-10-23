We tested the `drivers.text.writer` on a 2693573 point lasfile, keeping the X, Y, Z, Red, Green, Blue, Intensity, PointSourceId, and Classification dimensions. The output file size comparisons are below, and the complete pipeline used to generate these files can be found [here](https://gist.github.com/3941759).

<table>
<thead>
<tr>
<th/>
<th>unzipped</th>
<th>gzip</th>
</tr>
</thead>
<tbody>
<tr>
<th>CSV</th>
<td>129M</td>
<td>31M</td>
</tr>
<tr>
<th>GeoJSON</th>
<td>666MB</td>
<td>64M</td>
</tr>
</tbody>
</table>

GeoJSON creates a large file, but it compresses well.
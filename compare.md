<table>
	<tr>
		<td>使用前</td>
		<td>现在</td>
	</tr>

	<tr>
		<td>
```JAVA

	List<Long> itemIds = new ArrayList<Long>();
	itemIds.add(itemId);
	
	sdkItemManager.findItemImageByItemIds(itemIds, null);
```
		</td>
		<td>
```JAVA
	sdkItemManager.findItemImageByItemIds(ConvertUtil.toList(itemId), null);
```
		</td>
	</tr>

	<tr>
		<td>使用前</td>
		<td>现在</td>
	</tr>
</table>

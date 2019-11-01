Kui allows you to divide your code into resource-producing logic versus view-decorating logic. This can lead to better code quality, and also allows the two aspects of logic to be hosted by different plugins.

In Kui, a plugin can register this mapping at initialization time. Kui will automatically associate the anticipated view modes with command responses.
# 3D Tilemap Tool for Unity

A Unity editor tool for painting layered grids and generating 3D levels from them.

## Installation

1. Extract `3D_tilemap_tool_for_unity.zip`.
2. Copy the `Editor` folder into your project's `Assets` folder.
3. Copy `TilemapGenerator3D.cs` into your project's `Assets` folder.
4. Create an empty GameObject and add the `TilemapGenerator3D` component to it.

## Usage

1. Set the grid dimensions and click **Initiate/Reset/Resize Grid**.
2. Add your tile objects and give each one a color.
3. Choose a brush number. It matches the tile object's position in the array, starting from 0.
4. Choose a layer. Layers also start from 0.
5. Choose a tool, such as the brush or the eraser, and paint the grid.
6. Click **Generate Map** when you finish painting.

To inspect the grid data, click **Check Grid Matrix**. It prints the matrix to the console.

## Images
<table>
  <tr style="border-collapse: collapse;">
    <td><img src="https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/1a56267c7de7935bcd63259b593a2393929bdc28/Image%20%26%20Video/Add_TileObject.gif" alt="Add TileObject"></td>
    <td><img src="https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/1a56267c7de7935bcd63259b593a2393929bdc28/Image%20%26%20Video/Painting_grid.gif" alt="Painting Grid"></td>
    <td><img src="https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/1a56267c7de7935bcd63259b593a2393929bdc28/Image%20%26%20Video/3D_generate.gif" alt="3D Generate"></td>
  </tr>
</table>

![Houses generated with this tool](https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/cf83a3d5c8acf8bae27d97480a7201878bc0f1ef/Image%20%26%20Video/3D_tilemap_tool_example_img.png)
![Inspector view](https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/cf83a3d5c8acf8bae27d97480a7201878bc0f1ef/Image%20%26%20Video/3D_tilemap_tool_inspector_view_for_cover.png)

### ❤️ Enjoying this tool?  
If this Unity tool saves you time and you'd like to support its development,  
consider buying me a coffee! Every donation motivates future updates:  

[![PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal)](https://www.paypal.com/donate/?hosted_button_id=WFZQJGKZHGEE8) or

![PayPal QR](https://github.com/ARTTonyTone/3D-Tilemap-Tool-For-Unity/blob/329041d7c2eff33cc3ee46b8bc21185206fc8b10/Image%20%26%20Video/Paypal_Donate_QR_Code.png)

*Note: This is an optional contribution. The tool remains free and open-source!*

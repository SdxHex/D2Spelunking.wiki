
![image](https://github.com/SdxHex/D2Spelunking/assets/39488762/1cdb1ebb-44b8-4dc5-b52a-98b9d7ed300d)

def markdown_for_set_items_with_menus(all_sets_data):
    markdown_text = "# Set Items\n\n"

    for set_name, set_data in all_sets_data.items():
        markdown_text += f"## {set_name}\n<details><summary>Set Details</summary>\n\n"

        # Set Bonuses
        markdown_text += "### Set Bonuses\n<ul>\n"
        for bonus_name, bonuses in set_data['bonuses'].items():
            markdown_text += f"<li>#### {bonus_name}\n<ul>\n"
            for bonus in bonuses:
                markdown_text += f"<li>- {bonus}</li>\n"
            markdown_text += "</ul></li>\n"
        markdown_text += "</ul>\n"

        # Set Items
        markdown_text += "### Set Items\n<ul>\n"
        for item in set_data['items']:
            markdown_text += f"<li><details><summary>{item['ItemName']}</summary>\n<ul>\n"
            markdown_text += f"<li>- Ilvl: {item['Ilvl']}</li>\n"
            markdown_text += f"<li>- LvlReq: {item['LvlReq']}</li>\n"
            if item['Properties']:
                markdown_text += "<li>- Properties:\n<ul>\n"
                for prop in item['Properties']:
                    markdown_text += f"<li>{prop}</li>\n"
                markdown_text += "</ul></li>\n"
            if item['AdditionalProperties']:
                markdown_text += "<li>- Additional Properties:\n<ul>\n"
                for aprop in item['AdditionalProperties']:
                    markdown_text += f"<li>{aprop}</li>\n"
                markdown_text += "</ul></li>\n"
            markdown_text += "</ul></details></li>\n"
        markdown_text += "</ul>\n"

        markdown_text += "\n</details>\n"

    return markdown_text

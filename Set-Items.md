def markdown_for_set_items_with_menus(all_sets_data):
    markdown_text = "# Set Items\n\n"

    for set_name, set_data in all_sets_data.items():
        markdown_text += f"## {set_name}\n\n<details><summary>Set Details</summary>\n\n"

        markdown_text += "<ul>\n<li>### Set Bonuses\n<ul>\n"
        for bonus_name, bonuses in set_data['bonuses'].items():
            markdown_text += f"<li>#### {bonus_name}\n<ul>\n"
            for bonus in bonuses:
                markdown_text += f"<li>- {bonus}</li>\n"
            markdown_text += "</ul>\n</li>\n"
        markdown_text += "</ul>\n</li>\n</ul>\n"

        markdown_text += "<ul>\n<li>### Set Items\n<ul>\n"
        for item in set_data['items']:
            markdown_text += f"<li><details><summary>{item['ItemName']}</summary>\n\n"
            markdown_text += f"<ul>\n<li>- Ilvl: {item['Ilvl']}</li>\n"
            markdown_text += f"<li>- LvlReq: {item['LvlReq']}</li>\n"
            if item['Properties']:
                markdown_text += "<li>- Properties:\n<ul>\n"
                for prop in item['Properties']:
                    markdown_text += f"<li>{prop}</li>\n"
                markdown_text += "</ul>\n</li>\n"
            if item['AdditionalProperties']:
                markdown_text += "<li>- Additional Properties:\n<ul>\n"
                for aprop in item['AdditionalProperties']:
                    markdown_text += f"<li>{aprop}</li>\n"
                markdown_text += "</ul>\n</li>\n"
            markdown_text += "</ul>\n</details></li>\n"
        markdown_text += "</ul>\n</li>\n</ul>\n"

        markdown_text += "\n</details>\n\n"
    
    return markdown_text

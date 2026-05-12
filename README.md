# Easy Custom Menu Plugin for Moodle

A powerful plugin for creating and managing custom navigation and user menus in Moodle with flexible conditional display rules.

## Features

### Menu Management
- Create custom navigation menus
- Create custom user menus
- Hide default Moodle menus (Home, Dashboard, My courses, Site administration)
- Drag-and-drop menu item ordering

### Conditional Display
- **Role-based**: Show/hide menus based on user roles
- **Context-based**: Display menus site-wide or in specific courses/activities
- **Language-based**: Show different menus based on user language preference
- **Time-based**: Set menu availability dates

### Menu Items
- Custom URLs and labels
- Open links in new browser tab
- Nested menu items support
- Icon support for menu items

### Technical Features
- Full Moodle 4.2+ compatibility
- Privacy API integration
- Modern JavaScript interface
- Responsive design
- Performance optimized

## Requirements

- Moodle 4.2+ (2023041800)
- PHP 7.4+
- JavaScript enabled in browser

## Installation

1. Download the plugin from GitHub
2. Extract to `[moodle]/local/easycustmenu/`
3. Log in as administrator
4. Go to "Site administration" → "Notifications"
5. Follow the installation instructions

## Configuration

### General Settings
1. Navigate to "Site administration" → "Plugins" → "Local plugins" → "Easy Custom Menu"
2. Enable the plugin
3. Configure global settings

### Creating Menus
1. Go to the Easy Custom Menu management page
2. Click "Add new menu"
3. Configure menu type (Navigation or User)
4. Set display conditions
5. Add menu items

### Menu Items
- **Label**: Display text for the menu item
- **URL**: Target URL (can be relative or absolute)
- **Icon**: Optional icon for the menu item
- **Open in new tab**: Check to open link in new window
- **Conditions**: Set when this item should be visible

## Database Structure

### local_easycustmenu_menus
Stores menu definitions with type and conditions.

### local_easycustmenu_items
Contains menu items with ordering and display rules.

### local_easycustmenu_conditions
Stores conditional display rules for menus and items.

## Capabilities

- `local/easycustmenu:manage` - Manage custom menus (administrators)
- `local/easycustmenu:view` - View custom menus (all users)

## Usage Examples

### Example 1: Role-based Menu
Create a menu visible only to teachers:
1. Create new navigation menu
2. Add condition: Role = Teacher
3. Add menu items for teacher tools

### Example 2: Course-specific Menu
Create a menu for a specific course:
1. Create new user menu
2. Add condition: Context = Course ID
3. Add course-specific resources

### Example 3: Multi-language Menu
Create different menus for different languages:
1. Create menu for English users
2. Add condition: Language = English
3. Create separate menu for Russian users
4. Add condition: Language = Russian

## Screenshots

![General setting](./pix/screenshot/general-setting.png)
*General plugin settings*

![Header Nav menu setting](./pix/screenshot/nav-menu.png)
*Navigation menu display*

![Nav menu edit setting](./pix/screenshot/nav-menu-form.png)
*Navigation menu editor*

![User menu setting](./pix/screenshot/user-menu.png)
*User menu display*

![User menu edit setting](./pix/screenshot/user-menu-form.png)
*User menu editor*

## File Structure

```
local/easycustmenu/
├── amd/src/                    # JavaScript modules
│   ├── conformdelete.js        # Confirmation dialogs
│   ├── ecm.js                  # Main plugin JavaScript
│   └── menu_items.js           # Menu item management
├── classes/                    # PHP classes
│   ├── external/               # Web services
│   ├── form/                   # Form classes
│   ├── handler/                # Menu handlers
│   ├── hooks/                  # Hooks API
│   ├── privacy/                # Privacy API
│   └── helper.php              # Helper functions
├── db/                         # Database files
│   ├── caches.php              # Cache definitions
│   ├── hooks.php               # Hook registrations
│   ├── install.xml             # Database schema
│   ├── services.php            # Web services
│   └── upgrade.php             # Upgrade scripts
├── lang/                       # Language files
├── pix/                        # Images and icons
│   ├── screenshot/             # Screenshots
│   ├── child_arrow.svg         # Menu arrows
│   └── child_indentation.svg   # Indentation icons
├── style/                      # CSS styles
├── templates/                  # Mustache templates
├── index.php                   # Main management page
├── edit.php                    # Menu editor
├── settings.php                # Plugin settings
├── lib.php                     # Library functions
└── version.php                 # Plugin version
```

## API

### JavaScript API
```javascript
// Example: Programmatically manage menus
require(['local_easycustmenu/ecm'], function(ecm) {
    ecm.refreshMenus();
    ecm.saveMenuOrder(menuData);
});
```

### PHP API
```php
// Get menus for current user
$menus = \local_easycustmenu\handler\easycustmenu_handler::get_user_menus();

// Check if menu should be displayed
$shouldDisplay = \local_easycustmenu\handler\easycustmenu_handler::check_conditions($menuId, $context);
```

## Troubleshooting

### Common Issues
1. **Menus not appearing**: Check display conditions and user permissions
2. **Menu items not saving**: Verify JavaScript is enabled and working
3. **Performance issues**: Clear Moodle cache and check database indexes

### Debugging
- Enable Moodle debugging for detailed error messages
- Check browser console for JavaScript errors
- Review Moodle logs for plugin activities

## Support

- Check the [GitHub repository](https://github.com/santoshtmp/moodle-local_easycustmenu) for updates
- Review Moodle logs for error details
- Ensure proper file permissions

## License

GNU GPL v3 or later

## Version Information

- Current version: 2.1.0
- Moodle compatibility: 4.2 to 4.5
- Release status: Stable

## Contributing

Contributions are welcome! Please:
1. Follow Moodle coding standards
2. Include tests for new features
3. Update documentation accordingly
4. Submit pull requests via GitHub
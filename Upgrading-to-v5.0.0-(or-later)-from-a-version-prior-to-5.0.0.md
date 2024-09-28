Version 5.0.0 and later of ***Ty Package Tracker*** ***(TyPT)*** is released as a Zen Cart `encapsulated` plugin, making it easier (going forward) to install, upgrade and remove the plugin from your site.

If you're upgrading from a version _prior to_ 5.0.0, you'll need to remove the files provided in that previous version before installing v5.0.0 of **TyPt**.  Those removals (and, in some cases, file updates) depend on the version of **TyPT** that is currently installed.

## Upgrading From v4.x.x

### Files to Remove

The files listed below must be removed from the store's file-system:

1. /includes/languages/english/extra_definitions/ty_package_tracker_definitions.php (also remove in any template-override directories)
2. /includes/modules/pages/account_history_info/header_php_typt.php
3. /includes/modules/sideboxes/track_orders.php (also remove in any template-override directories)
4. /includes/templates/template_default/sideboxes/tpl_track_orders.php (also remove in any template-override directories)
5. /YOUR_ADMIN/includes/auto_loaders/config.typt.php
6. /YOUR_ADMIN/includes/classes/observers/TyPackageTrackerAdminObserver.php
7. /YOUR_ADMIN/includes/functions/ty_package_tracker_functions.php
8. /YOUR_ADMIN/includes/init_includes/init_typt_config.php
9. /YOUR_ADMIN/includes/languages/english/extra_definitions/ty_package_tracker_admin_definitions.php
10. /YOUR_ADMIN/includes/modules/ty_package_tracker ... remove the entire directory and the two files it contains.

### Storefront Changes to Remove

There was one template-related change made by versions of ***TyPT*** v4.x.x, in `/includes/templates/*/templates/tpl_account_history_info.php`.

Find this section

```php
<?php 
//-bof-ty_package_tracker  *** 1 of 1 ***
    $display_track_id = '';
    if (defined('TY_TRACKER_VERSION')) {
        $display_track_id .= (!empty($statuses['track_id1'])) ? '<b>' . CARRIER_NAME_1 . '</b>' . ':&nbsp;&nbsp;<a href="' . CARRIER_LINK_1 . nl2br(zen_output_string_protected($statuses['track_id1'])) . '" target="_blank" rel="noopener noreferrer">' . nl2br(zen_output_string_protected($statuses['track_id1'])) . '</a>' : '';
        $display_track_id .= (!empty($statuses['track_id2'])) ? '<b>' . CARRIER_NAME_2 . '</b>' . ':&nbsp;&nbsp;<a href="' . CARRIER_LINK_2 . nl2br(zen_output_string_protected($statuses['track_id2'])) . '" target="_blank" rel="noopener noreferrer">' . nl2br(zen_output_string_protected($statuses['track_id2'])) . '</a>' : '';
        $display_track_id .= (!empty($statuses['track_id3'])) ? '<b>' . CARRIER_NAME_3 . '</b>' . ':&nbsp;&nbsp;<a href="' . CARRIER_LINK_3 . nl2br(zen_output_string_protected($statuses['track_id3'])) . '" target="_blank" rel="noopener noreferrer">' . nl2br(zen_output_string_protected($statuses['track_id3'])) . '</a>' : '';
        $display_track_id .= (!empty($statuses['track_id4'])) ? '<b>' . CARRIER_NAME_4 . '</b>' . ':&nbsp;&nbsp;<a href="' . CARRIER_LINK_4 . nl2br(zen_output_string_protected($statuses['track_id4'])) . '" target="_blank" rel="noopener noreferrer">' . nl2br(zen_output_string_protected($statuses['track_id4'])) . '</a>' : '';
        $display_track_id .= (!empty($statuses['track_id5'])) ? '<b>' . CARRIER_NAME_5 . '</b>' . ':&nbsp;&nbsp;<a href="' . CARRIER_LINK_5 . nl2br(zen_output_string_protected($statuses['track_id5'])) . '" target="_blank" rel="noopener noreferrer">' . nl2br(zen_output_string_protected($statuses['track_id5'])) . '</a>' : '';
    }

    if ($display_track_id !== '' && !empty($statuses['comments'])) {
        $display_track_id = '<br>' . $display_track_id;
    }
    if (!empty($statuses['comments']) || $display_track_id !== '') {
         echo nl2br(zen_output_string($statuses['comments'], false, $protected)) . $display_track_id;
    }
?>
       </td> 
<?php
//-eof-ty_package_tracker  *** 1 of 1 ***
?>
```

... and change it back to the original version, making sure to remove the leading `<?php` and trailing `?>`.

```php
    if (!empty($statuses['comments']) || $display_track_id !== '') {
         echo nl2br(zen_output_string($statuses['comments'], false, $protected)) . $display_track_id;
    }
?>
       </td>
```

## Upgrading From a Version Prior to v4.0.0

### Files to Remove

The files listed below must be removed from the store's file-system:

1. /includes/extra_datafiles/track_orders.php
2. /includes/languages/english/tracker.php
3. /includes/languages/english/extra_definitions/track_order.php
4. /includes/languages/english/YOUR_TEMPLATE/tracker.php
5. /includes/modules/pages/tracker/header_php.php
6. /includes/templates/YOUR_TEMPLATE/templates/tpl_tracker_default.php
7. /YOUR_ADMIN/tracker.php
8. /YOUR_ADMIN/images/icon_track.gif
9. /YOUR_ADMIN/includes/typt_stylesheet.css
10. /YOUR_ADMIN/includes/boxes/extra_boxes/tracker_customers_dhtml.php
11. /YOUR_ADMIN/includes/extra_datafiles/tracker.php
12. /YOUR_ADMIN/includes/extra_datafiles/typackage_defines.php
13. /YOUR_ADMIN/includes/extra_datafiles/typackage_filenames.php
14. /YOUR_ADMIN/includes/functions/extra_functions/common_orders_functions.php
15. /YOUR_ADMIN/includes/languages/english/tracker.php
16. /YOUR_ADMIN/includes/languages/english/images/button_track.gif

### Core-File Changes to Remove

This section identifies, file-by-file, the in-core edits made by versions of ***TyPT*** prior to v4.0.0.

#### Storefront Changes to Remove

##### /includes/languages/YOUR_TEMPLATE/english.php

Close to the end of the file, remove the following lines:

```php
//text for Ty Package Tracker sidebox heading
  define('BOX_HEADING_TRACK_ORDERS', 'Previous Orders');
```

 If those were the only changes to the file, when compared to `/includes/languages/english.php`, you can safely remove this template-override file.

##### /includes/languages/english/YOUR_TEMPLATE/account_history_info.php

Close to the end of the file, remove the following lines:

```php
// Begin Ty Package Tracker
define('TABLE_HEADING_TRACKING_ID', 'Tracking ID');
// End Ty Package Tracker
```

##### /includes/modules/pages/account_history_info/header_php.php

Remove the ***TyPT***-specific changes to this file, noting that the changes might be slightly different, based on your Zen Cart version.

```php
// Begin Ty Package Tracker
$statuses_query = "SELECT os.orders_status_name, osh.date_added, osh.comments, osh.track_id1, osh.track_id2, osh.track_id3, osh.track_id4, osh.track_id5
                   FROM   " . TABLE_ORDERS_STATUS . " os, " . TABLE_ORDERS_STATUS_HISTORY . " osh
                   WHERE      osh.orders_id = :ordersID
                   AND        osh.orders_status_id = os.orders_status_id
                   AND        os.language_id = :languagesID
                   AND        osh.customer_notified >= 0
                   ORDER BY   osh.date_added";
// End Ty Package Tracker

$statuses_query = $db->bindVars($statuses_query, ':ordersID', $_GET['order_id'], 'integer');
$statuses_query = $db->bindVars($statuses_query, ':languagesID', $_SESSION['languages_id'], 'integer');
$statuses = $db->Execute($statuses_query);
$statusArray = array();

while (!$statuses->EOF) {

// Begin Ty Package Tracker
  $statusArray[] = array('date_added'=>$statuses->fields['date_added'],
  'orders_status_name'=>$statuses->fields['orders_status_name'],
  'comments'=>$statuses->fields['comments'],
  'track_id1'=>$statuses->fields['track_id1'],
  'track_id2'=>$statuses->fields['track_id2'],
  'track_id3'=>$statuses->fields['track_id3'],
  'track_id4'=>$statuses->fields['track_id4'],
  'track_id5'=>$statuses->fields['track_id5']
  );
  $statuses->MoveNext();
}
// End Ty Package Tracker
```

You'll remove the `, osh.track_id1, osh.track_id2, osh.track_id3, osh.track_id4, osh.track_id5` from the query's **SELECT** clause as well as the inclusion of the `track_id`***n*** elements from the `$statusArray`.

#### Admin Changes to Remove

##### /YOUR_ADMIN/orders.php

Removing various edits, which are replaced by observer-class handling, five (5) sections total.

1. Find and remove the following section

```php
// BEGIN TY TRACKER 
      $updated_by = zen_updated_by_admin();
      $status_updated = zen_update_orders_history($oID, $comments, $updated_by, $status, $customer_notified, $email_include_message);
// END TY TRACKER
```

2. Find the following section

```php
// TY TRACKER 5 BEGIN - Add Super Orders Order Navigation Functionality

    $prev_button = '';
    $result = $db->Execute("SELECT orders_id
    					FROM " . TABLE_ORDERS . " 
					WHERE orders_id < " . (int)$oID . "
					ORDER BY orders_id DESC 
					LIMIT 1");
    if ($result->RecordCount()) {
          $prev_button = '<a role="button" class="btn btn-default" href="' . zen_href_link(FILENAME_ORDERS, 'oID=' . $result->fields['orders_id'] . '&action=edit') . '">&laquo; ' . $result->fields['orders_id'] . '</a>';
    }

    $next_button = '';
    $result = $db->Execute("SELECT orders_id 
					FROM " . TABLE_ORDERS . " 
					WHERE orders_id > " . (int)$oID . "
					ORDER BY orders_id ASC 
					LIMIT 1");
    if ($result->RecordCount()) {
          $next_button = '<a role="button" class="btn btn-default" href="' . zen_href_link(FILENAME_ORDERS, 'oID=' . $result->fields['orders_id'] . '&action=edit') . '">' . $result->fields['orders_id'] . ' &raquo;</a>';
    }
    else {
      $next_button = '<button type="button" class="btn btn-default" TYPE="BUTTON" VALUE="' . BUTTON_TO_LIST . '" ONCLICK="window.location.href=\'' . zen_href_link(FILENAME_ORDERS) . '\'">';
    }
// TY TRACKER 5 END - Add Super Orders Order Navigation Functionality
```

3. Find these sections (`TY TRACKER 3` and `TY TRACKER 4`) and remove them.

```php
    <table class="table-condensed table-striped table-bordered">
          <thead>
        <tr>
              <th class="text-center"><?php echo TABLE_HEADING_DATE_ADDED; ?></th>
              <th class="text-center"><?php echo TABLE_HEADING_CUSTOMER_NOTIFIED; ?></th>
              <th class="text-center"><?php echo TABLE_HEADING_STATUS; ?></th>
              <!-- BEGIN TY TRACKER 3 - DISPLAY TRACKING ID IN COMMENTS TABLE ------------------------------->
              <th class="text-center"><?php echo TABLE_HEADING_TRACKING_ID; ?>
            </td>
            
            <!-- END TY TRACKER 3 - DISPLAY TRACKING ID IN COMMENTS TABLE ------------------------------------------------------------> 
          <th class="text-center"><?php echo TABLE_HEADING_COMMENTS; ?></th>
              <th class="text-center"><?php echo TABLE_HEADING_UPDATED_BY; ?></th>
            </tr>
      </thead>
          <tbody>
        <?php

// BEGIN TY TRACKER 4 - INCLUDE DATABASE FIELDS IN STATUS TABLE ------------------------------
    $orders_history = $db->Execute("select orders_status_id, date_added, customer_notified, track_id1, track_id2, track_id3, track_id4, track_id5, comments, updated_by
                                    FROM " . TABLE_ORDERS_STATUS_HISTORY . "
                                    WHERE orders_id = '" . zen_db_input($oID) . "'
                                    ORDER BY date_added");
// END TY TRACKER 4 - INCLUDE DATABASE FIELDS IN STATUS TABLE -----------------------------------------------------------

```

4. Find this section and remove it.

```php
              <?php
// BEGIN TY TRACKER 5 - DEFINE TRACKING INFORMATION ----------------
        $display_track_id = '&nbsp;';
	$display_track_id .= (empty($orders_history->fields['track_id1']) ? '' : CARRIER_NAME_1 . ": <a href=" . CARRIER_LINK_1 . nl2br(zen_output_string_protected($orders_history->fields['track_id1'])) . ' target="_blank">' . nl2br(zen_output_string_protected($orders_history->fields['track_id1'])) . "</a>&nbsp;" );
	$display_track_id .= (empty($orders_history->fields['track_id2']) ? '' : CARRIER_NAME_2 . ": <a href=" . CARRIER_LINK_2 . nl2br(zen_output_string_protected($orders_history->fields['track_id2'])) . ' target="_blank">' . nl2br(zen_output_string_protected($orders_history->fields['track_id2'])) . "</a>&nbsp;" );
	$display_track_id .= (empty($orders_history->fields['track_id3']) ? '' : CARRIER_NAME_3 . ": <a href=" . CARRIER_LINK_3 . nl2br(zen_output_string_protected($orders_history->fields['track_id3'])) . ' target="_blank">' . nl2br(zen_output_string_protected($orders_history->fields['track_id3'])) . "</a>&nbsp;" );
	$display_track_id .= (empty($orders_history->fields['track_id4']) ? '' : CARRIER_NAME_4 . ": <a href=" . CARRIER_LINK_4 . nl2br(zen_output_string_protected($orders_history->fields['track_id4'])) . ' target="_blank">' . nl2br(zen_output_string_protected($orders_history->fields['track_id4'])) . "</a>&nbsp;" );
	$display_track_id .= (empty($orders_history->fields['track_id5']) ? '' : CARRIER_NAME_5 . ": <a href=" . CARRIER_LINK_5 . nl2br(zen_output_string_protected($orders_history->fields['track_id5'])) . ' target="_blank">' . nl2br(zen_output_string_protected($orders_history->fields['track_id5'])) . "</a>&nbsp;" );
        echo '            <td>' . $display_track_id . '</td>' . "\n";
// END TY TRACKER 5 - DEFINE TRACKING INFORMATION -------------------------------------------------------------------                    
                    ?>
```

5. Find this section and remove it.

```php
          <!-- BEGIN TY TRACKER 6 - ENTER TRACKING INFORMATION -->
          <?php for($i=1;$i<=5;$i++) {
                if(constant('CARRIER_STATUS_' . $i) == 'True')
			{ ?>
          <div class="form-group">
        <label class="col-sm-3 control-label"><?php echo constant('CARRIER_NAME_' . $i); ?></label>
        <div class="col-sm-9"> <?php echo zen_draw_input_field('track_id[' . $i . ']', '', 'class="form-control"'); ?> </div>
      </div>
          <?php } } ?>
          <!-- END TY TRACKER 6 - ENTER TRACKING INFORMATION -->
```

##### /YOUR_ADMIN/includes/languages/english/orders.php

Close to the end of the file, remove the following block of ***TyPT*** additions:

```php
// BEGINTY TRACKER ----------------------------------------------
define('HEADING_TITLE_ORDER_DETAILS', 'Order # ');
define('TABLE_HEADING_TRACKING_ID', 'Tracking ID');
define('TABLE_HEADING_CARRIER_NAME', 'Carrier');
define('ENTRY_ADD_TRACK', 'Add Tracking ID');
define('IMAGE_TRACK', 'Add Tracking ID');
define('EMAIL_TEXT_COMMENTS_TRACKING_UPDATE', '<em>Items from your order will be shipping soon!</em>'); 
// END TY TRACKER -------------------------------------------------
```
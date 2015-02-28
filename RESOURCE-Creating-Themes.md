For any help, you can visit our forum [here](http://tangobb.net/node.php/v/help.6).
Look at our GitHub repository for the experimental theme of TangoBB for a more practical approach [here](https://github.com/TangoBB/TangoBB-Origin).

Themes folders are located in `/public/themes`.

For every theme, there are 5 **required** files.
* buttons.php
* entities.php
* forum.php
* members.php
* page.php

**buttons.php**

This entity file contains buttons used throughout the forum.

**entities.php**

This entity file contains important markups that is used throughout the forum.

**forum.php**

This template file contains the structure for `forum.php` in the root directory.

**members.php**

This template file contains the structure for `members.php` in the root directory.

**page.php**

This template file contains the structure for all other pages in the root directory.

# Checking if Facebook Authentication is enabled.
Available in `forum.php`, `members.php`, `page.php`.
**TangoBB 1.1.0 and newer.**
```html
@if ($TANGO->data['facebook_authenticate'] == "1")
<a href="%facebook_login_url%" class="btn btn-info btn-sm"><i class="fa fa-facebook"></i> Sign In with Facebook</a>
@endif
```
# Check if user is logged in.
Available in `forum.php`, `members.php`, `page.php`.
**TangoBB 1.0.4 and newer.**
```html
@if ($TANGO->sess->isLogged)
Contents here for users who are logged in.
@else
Contents here for users who are not logged in.
@endif
```
# User Navigation
User have to be logged in or it will return an error.
Available in `forum.php, `members.php`, `page.php`.
**TangoBB 1.0.4 and newer.**
```html
<ul class="dropdown-menu" role="menu">
  @foreach ($TANGO->user->userLinks() as $name => $link)
    <li>
      <a href="{{ $link }}">
        {{ $name }}
      </a>
    </li>
    @endforeach
</ul>
```
# Private Mesages
User have to be logged in or it will return an error.
Available in `forum.php`, `members.php`, `page.php`.
**TangoBB 1.1.0 and newer.**
```html
<ul class="dropdown-menu dropdown-messages" role="menu">
  @if (count($TANGO->user->userMessages()) > 0)
    @foreach ($TANGO->user->userMessages() as $msg)
    <li>
      <a href="{{ $msg['view_url'] }}">
        <h4>
          {{ $msg['message_title'] }}
          <br />
          <small>By {{ $msg['message_sender'] }} at
          {{ date('F j, Y', $msg['message_time']) }}</small>
        </h4>
      </a>
    </li>
    @endforeach
  @else
    <li role="presentation" class="dropdown-header">No Messages</li>
  @endif
  <li><a href="%site_url%/conversations.php/cmd/new">New Message</a></li>
</ul>
```
# Private Mesages
User have to be logged in or it will return an error.
Available in `forum.php`, `members.php`, `page.php`.
**TangoBB 1.3.0-A4 and newer.**
```html
<li class="dropdown">
  <a href="#" class="dropdown-toggle" data-toggle="dropdown" style="overflow:auto;">
    <i class="fa fa-bell"></i>
    @if (count($TANGO->user->notifications()) > 0)
    <span class="badge">
      {{ count($TANGO->user->notifications()) }}
    </span>
    @endif
  </a>
  <ul class="dropdown-menu">
    @if (count($TANGO->user->notifications()) < 1)
    <li role="presentation" class="disabled"><a role="menuitem" tabindex="-1" href="#">No new notifications yet.</a></li>
    @else
    @foreach ($TANGO->user->notifications() as $note)
    <li><a href="{{ $note['notice_link'] }}">
      {{ $note['notice_content'] }}
      <small class="text-muted">{{ date('F j, Y', $note['time_received']) }}</small>
    </a>
  </li>
  @endforeach
  {{ $TANGO->user->clearNotification() }}
  @endif
  </ul>
</li>
```
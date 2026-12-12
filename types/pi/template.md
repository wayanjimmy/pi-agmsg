<!-- Pi extension owns /agmsg and manually checks inbox. -->
<!-- agmsg:slot delivery -->
<!-- agmsg:render-overlay __AGENT_TYPE__ -->
  5. Pi currently supports manual inbox checks only; delivery stays off.
<!-- /agmsg:slot delivery -->
<!-- agmsg:slot mode -->
If argument is "delivery" or "mode", run `delivery.sh status __AGENT_TYPE__ "$(pwd)"`.
Only `off` is supported for Pi; reject `agmsgd`, `monitor`, `turn`, and `both`.
<!-- /agmsg:slot mode -->

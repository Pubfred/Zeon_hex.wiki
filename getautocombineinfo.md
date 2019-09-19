getautocombineinfo
Returns the autocombinerewards settings
Result:
1. enabled   (string) The feature turned "on" or "off".
2. threshold (numeric) If enabled on, returns autocombine threshold.
3. frequency (variable) If enabled, returns frequency in blocks, or "nextblock" if one time. If one time already run, "startup" is returned

￼
getautocombineinfo
{
  "enabled": "off"
}
￼

getautocombineinfo
{
  "enabled": "on",
  "threshold": 0,
  "frequency": "nextblock"
}


getautocombineinfo
{
  "enabled": "off",
  "threshold": 0,
  "frequency": "startup"
}



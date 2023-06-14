

def wrap_text($s):
  $s |  "* " + gsub("(?<a>[\\s\\S]{70,85}) "; .a + "\n  ";"m" );


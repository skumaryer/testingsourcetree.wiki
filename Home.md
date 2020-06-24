``````````Welcome to the testingsourcetree wiki!
`class Entry(models.Model):
"""Learning log entries for a topic."""

topic = models.ForeignKey(Topic)
text = models.TextField()
date_added = models.DateTimeField(
auto_now_add=True)

def __str__(self):
return self.text[:50] + "..."
`
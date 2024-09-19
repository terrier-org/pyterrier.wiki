Minimum Python version changes:
 - simplify Union typing notation once we are at 3.10
 - remove Python version check in https://github.com/terrier-org/pyterrier/blob/f8e47fbf5fb8f66c30cae897b76d6807d0c6f652/pyterrier/terrier/java.py#L438-L441


Planned Deprecations:
 - old signature for pt.Experiment
 - remove support for >> lambda
 - remove support for .transform(str) in Retriever
 - warning for 9 values in rank cutoff https://github.com/terrier-org/pyterrier/blob/f8e47fbf5fb8f66c30cae897b76d6807d0c6f652/pyterrier/ops.py#L186-L187
 - pt.init() etc.
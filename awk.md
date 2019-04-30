# If the input line contains a pattern, print a column
# 2 solutions - one using a variable argument, the other using the builtin "ENVIRON" array
docker images | awk  -v docker_image=${DOCKER_IMAGE} '$1 ~ docker_image { print $3 }'
docker images | awk  '$1 ~ ENVIRON["DOCKER_IMAGE"] { print $3 }'
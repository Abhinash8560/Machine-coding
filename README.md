function sortedValue(arr) {
  const data = {};

  for (let i = 0; i < arr.length; i++) {
    if (data[arr[i]]) {
      data[arr[i]].count++;
    } else {
      data[arr[i]] = { count: 1, initialIndex: i };
    }
  }

  return Object.keys(data)
    .filter(key => data[key].count > 1)
    .sort((a, b) => {
      if (data[a].count !== data[b].count) {
        return data[b].count - data[a].count;
      }
      return data[a].initialIndex - data[b].initialIndex;
    })
    .map(Number);
}

const input = [7, 3, 2, 2, 2, 3, 6, 4, 6, 5, 5, 8, 7, 7];
console.log(sortedValue(input))

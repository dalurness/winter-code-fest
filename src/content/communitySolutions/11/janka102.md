---
descriptions: ["ruby", "go"]
---

## 2026

```go
package main

import (
	"bufio"
	"cmp"
	"fmt"
	"log"
	"math"
	"os"
	"slices"
	"strconv"
)

type Elf struct {
	name  string
	speed float64
	work  int
}

var elves = []Elf{{"Snap", 1.4, 0}, {"Crackle", 0.7, 0}, {"Pop", 1.1, 0}, {"Steve", 1.0, 0}}

func main() {
	file, err := os.Open("/workspace/days/11/presents.txt")
	if err != nil {
		log.Fatalf("%v", err)
	}
	defer file.Close()

	// fmt.Printf("%v\n", elves)
	scanner := bufio.NewScanner(file)
	scanner.Split(bufio.ScanWords)

	elapsed := 0

	for scanner.Scan() {
		present, err := strconv.ParseFloat(scanner.Text(), 32)
		if err != nil {
			log.Fatalf("%v", err)
		}

		freeElfI := slices.IndexFunc(elves, func(e Elf) bool {
			return e.work == 0
		})

		// if no free elves, then free one up
		if freeElfI < 0 {
			// find minimum work
			freeElfI = 0
			for i := 1; i < len(elves); i++ {
				if elves[i].work < elves[freeElfI].work {
					freeElfI = i
				}
			}

			// reduce all elves' work by that much and advance the elapsed time
			reduce := elves[freeElfI].work
			for i := range len(elves) {
				elves[i].work -= reduce
			}
			elapsed += reduce
		}

		elves[freeElfI].work = int(math.Ceil(present/elves[freeElfI].speed)) + 1

		// fmt.Printf("%v\n", elves)
	}

	if err = scanner.Err(); err != nil {
		log.Fatalf("%v", err)
	}

	// add the max time left
	maxElf := slices.MaxFunc(elves, func(a, b Elf) int {
		return cmp.Compare(a.work, b.work)
	})
	elapsed += maxElf.work

	fmt.Printf("%d\n", elapsed)
}
```

## 2025

```ruby
class Day04
  def initialize(filename)
    @filename = filename
  end

  def solve
    total_time = 0

    # Snap, Crackle, Pop, and Steve, one of the better looking elves
    elves_multiplyer = [1.4, 0.7, 1.1, 1]
    working_elves = [0, 0, 0, 0] # how long each elf is still working on a present

    File.open(@filename).each(' ') do |present|
      time = present.to_i
      next_elf = working_elves.find_index(0) # find first non-working elf

      # if they are all working then advance time by the minimum time left for an elf to finish
      if next_elf.nil?
        min_time_left = working_elves.min
        total_time += min_time_left
        working_elves = working_elves.map { |t| t - min_time_left }
        next_elf = working_elves.find_index(0)
      end

      # get that elf workin
      time_needed = (time / elves_multiplyer[next_elf]).ceil + 1
      working_elves[next_elf] = time_needed
    end.close

    max_time_left = working_elves.max
    total_time += max_time_left

    puts "Total Time: #{total_time} minutes"
  end
end

# Expects the input file to be named 04.txt and in the current working directory
if __FILE__ == $PROGRAM_NAME
  challenge = Day04.new('04.txt')
  challenge.solve
end
```
